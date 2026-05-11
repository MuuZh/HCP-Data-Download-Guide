You can find documentation about the data at:
https://www.humanconnectome.org/study/hcp-young-adult/document/1200-subjects-data-release

At https://www.humanconnectome.org/study/hcp-young-adult, you can find the [1200 Subjects Data Release](https://www.humanconnectome.org/study/hcp-young-adult/document/1200-subjects-data-release) (Released on 03/01/2017). Clicking [Download Data on ConnectomeDB](https://db.humanconnectome.org/) will redirect you to https://balsa.wustl.edu/.

**The original `db.humanconnectome.org` was taken offline on 2025-10-01. The HCP-YA data portal has been changed to "ConnectomeDB powered by BALSA".** To access the HCP-YA data, you need to log in to BALSA, click the **ConnectomeDB** tab, and agree to the HCP Open Access Data Use Terms.

- → Navigate to **HCP-Young Adult 2025 / HCP-YA**
- → Go to the **Data Use Terms** tab and agree to the HCP-YA Open Access Data Use Terms
- → Enter the **HCP-Young Adult 2025** project
- → Click **"Get/Reset AWS S3 access"** in the upper right corner
- → Generate your **Access Key / Secret Access Key**

**BALSA now implements AWS S3 key generation/regeneration for accessing the HCP S1200 Release 2017 data, including Retest, MEG, and GroupAvg PTN.** The entry point is located in the upper right corner of the HCP-Young Adult 2025 or Retest project page by clicking **"Get/Reset AWS S3 access"**.

After obtaining the keys, configure them on your local machine:

First, install the AWS CLI according to your operating system by following the instructions at: https://docs.aws.amazon.com/cli/latest/userguide/getting-started-install.html#getting-started-install-instructions

Configure your credentials (you don't need to run a command for this block, just keep this info handy for the configuration step):

```text
AWS Access Key ID: <Your Access Key generated from BALSA>
AWS Secret Access Key: <Your Secret Access Key generated from BALSA>
Default region name: ap-southeast-2
Default output format: json
```

_Note: `ap-southeast-2` is the AWS region in Sydney._

Next, verify the connection:

```bash
aws s3 ls s3://hcp-openaccess/HCP_1200/ --profile hcp
```

You should see an output similar to this:

```text
PRE 100206/
PRE 100307/
PRE 100408/
PRE 100610/
PRE 101006/
PRE 101107/
PRE 101309/
PRE 101410/
PRE 101915/
PRE 102008/
```

These are the subject directories. You can quickly view basic information about a specific subject at: https://balsa.wustl.edu/project?project=HCP_YA.

You can then check which experiments are available for a specific subject:

```bash
aws s3 ls s3://hcp-openaccess/HCP_1200/102109/MNINonLinear/Results/ --profile hcp
```

This should output:

```text
PRE rfMRI_REST1_LR/
PRE rfMRI_REST1_RL/
PRE rfMRI_REST2_LR/
PRE rfMRI_REST2_RL/
PRE tfMRI_EMOTION/
PRE tfMRI_EMOTION_LR/
PRE tfMRI_EMOTION_RL/
PRE tfMRI_GAMBLING/
PRE tfMRI_GAMBLING_LR/
PRE tfMRI_GAMBLING_RL/
PRE tfMRI_LANGUAGE/
PRE tfMRI_LANGUAGE_LR/
PRE tfMRI_LANGUAGE_RL/
PRE tfMRI_MOTOR/
PRE tfMRI_MOTOR_LR/
PRE tfMRI_MOTOR_RL/
PRE tfMRI_RELATIONAL/
PRE tfMRI_RELATIONAL_LR/
PRE tfMRI_RELATIONAL_RL/
PRE tfMRI_SOCIAL/
PRE tfMRI_SOCIAL_LR/
PRE tfMRI_SOCIAL_RL/
PRE tfMRI_WM/
PRE tfMRI_WM_LR/
PRE tfMRI_WM_RL/
```

For this example, we need `REST1`, as well as any task datasets you are interested in. You can check the specific meaning of each dataset in the documentation page mentioned earlier. Here, we will use `MOTOR` and `LANGUAGE` as examples.

First, create a `.sh` bash script. This script has been tested on WSL-Ubuntu and should also run on macOS. Create the script `test_grep_files.sh` as follows:

```bash
SUB=102109
TASKS='MOTOR|LANGUAGE'

aws s3 ls s3://hcp-openaccess/HCP_1200/${SUB}/MNINonLinear/Results/ \
  --recursive \
  --profile hcp \
  --region us-east-1 \
| awk '{print $4}' \
| grep -E "(rfMRI_REST[1]_LR|tfMRI_(${TASKS})_LR)/.*_LR_Atlas_MSMAll.dtseries\.nii$"
```

If you encounter permission issues, grant execution rights to the script before running it:

```bash
chmod +x test_grep_files.sh
```

Run the script:

```bash
❯ ./test_grep_files.sh
HCP_1200/102109/MNINonLinear/Results/rfMRI_REST1_LR/rfMRI_REST1_LR_Atlas_MSMAll.dtseries.nii
HCP_1200/102109/MNINonLinear/Results/tfMRI_LANGUAGE_LR/tfMRI_LANGUAGE_LR_Atlas_MSMAll.dtseries.nii
HCP_1200/102109/MNINonLinear/Results/tfMRI_MOTOR_LR/tfMRI_MOTOR_LR_Atlas_MSMAll.dtseries.nii
```

You should see these CIFTI files listed in the output.

### Downloading Files

Create a new file named `subs.txt` to specify which subjects you want to download. Let's look at an example:

```text
102109
100206
100307
```

Next, we will use a download script named `download_hcp1200_cifti.sh`:

```bash
#!/usr/bin/env bash
set -euo pipefail

PROFILE="${PROFILE:-hcp}"
REGION="${REGION:-ap-southeast-2}"
BUCKET="s3://hcp-openaccess"

SUB_FILE="${1:-subs.txt}"
TASK_REGEX="${2:-MOTOR|LANGUAGE}"
DEST_ROOT="${3:-HCP1200_selected}"

# Default is REST1_LR only; if you want both REST1 and REST2, set REST_RUNS_REGEX='1|2' before running.
REST_RUNS_REGEX="${REST_RUNS_REGEX:-1}"

# Default is dry-run for previewing; set DRYRUN=0 to execute the actual download after confirmation.
DRYRUN="${DRYRUN:-1}"

mkdir -p "${DEST_ROOT}"

echo "Subject file : ${SUB_FILE}"
echo "Tasks        : ${TASK_REGEX}"
echo "Rest runs    : REST${REST_RUNS_REGEX}_LR"
echo "Output dir   : ${DEST_ROOT}"
echo "AWS profile  : ${PROFILE}"
echo "Dry run      : ${DRYRUN}"
echo

while read -r SUB; do
  [[ -z "${SUB}" ]] && continue
  [[ "${SUB}" =~ ^# ]] && continue

  echo "===== Subject ${SUB} ====="

  PREFIX="HCP_1200/${SUB}/MNINonLinear/Results/"

  aws s3 ls "${BUCKET}/${PREFIX}" \
    --recursive \
    --profile "${PROFILE}" \
    --region "${REGION}" \
  | awk '{print $4}' \
  | grep -E "${PREFIX}(rfMRI_REST(${REST_RUNS_REGEX})_LR|tfMRI_(${TASK_REGEX})_LR)/.*_LR_Atlas_MSMAll.dtseries\.nii$" \
  | while read -r KEY; do

      SRC="${BUCKET}/${KEY}"

      # Save locally as:
      # HCP1200_selected/102109/MNINonLinear/Results/...
      REL="${KEY#HCP_1200/}"
      DST="${DEST_ROOT}/${REL}"

      mkdir -p "$(dirname "${DST}")"

      if [[ "${DRYRUN}" == "1" ]]; then
        echo "[DRYRUN] aws s3 cp \"${SRC}\" \"${DST}\""
      else
        echo "[DOWNLOAD] ${SRC}"
        aws s3 cp "${SRC}" "${DST}" \
          --profile "${PROFILE}" \
          --region "${REGION}"
      fi
    done

  echo
done < "${SUB_FILE}"
```

Give the script execution permissions:

```bash
chmod +x download_hcp1200_cifti.sh
```

#### Previewing which files to download

For example, to download `REST1_LR`, `MOTOR_LR`, `LANGUAGE_LR`, and `EMOTION_LR` for multiple subjects:

```bash
./download_hcp1200_cifti.sh subs.txt 'MOTOR|LANGUAGE|EMOTION'
```

This will not actually download the files yet; it will only perform a dry run and display something like this:

```text
[DRYRUN] aws s3 cp "s3://hcp-openaccess/HCP_1200/102109/MNINonLinear/Results/rfMRI_REST1_LR/..." "HCP1200_selected/102109/MNINonLinear/Results/rfMRI_REST1_LR/..."
[DRYRUN] aws s3 cp "s3://hcp-openaccess/HCP_1200/102109/MNINonLinear/Results/tfMRI_MOTOR_LR/..." "HCP1200_selected/102109/MNINonLinear/Results/tfMRI_MOTOR_LR/..."
```

#### Executing the actual download

Once you have confirmed the files in the dry run, start the actual download:

```bash
DRYRUN=0 ./download_hcp1200_cifti.sh subs.txt 'MOTOR|LANGUAGE'
```

The output directory structure will look like this:

```text
HCP1200_selected/
└── 102109/
    └── MNINonLinear/
        └── Results/
            ├── rfMRI_REST1_LR/
            │   └── rfMRI_REST1_LR_Atlas_MSMAll....dtseries.nii
            ├── tfMRI_MOTOR_LR/
            │   └── tfMRI_MOTOR_LR_Atlas_MSMAll.dtseries.nii
            └── tfMRI_LANGUAGE_LR/
                └── tfMRI_LANGUAGE_LR_Atlas_MSMAll.dtseries.nii
```

#### Downloading both REST1 and REST2

If you want to download both `REST1` and `REST2` simultaneously:

```bash
REST_RUNS_REGEX='1|2' DRYRUN=0 ./download_hcp1200_cifti.sh subs.txt 'MOTOR|LANGUAGE'
```

#### Excluding Resting-State Data

If you only want the task data and do not want any resting-state data, change the following line in the `download_hcp1200_cifti.sh` script:

```bash
grep -E "${PREFIX}(rfMRI_REST(${REST_RUNS_REGEX})_LR|tfMRI_(${TASK_REGEX})_LR)/.*_LR_Atlas_MSMAll.dtseries\.nii$" \
```

**To:**

```bash
grep -E "${PREFIX}tfMRI_(${TASK_REGEX})_LR/.*_LR_Atlas_MSMAll.dtseries\.nii$" \
```
