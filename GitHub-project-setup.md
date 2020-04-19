## Create repo

## Add developers

## Import labels
1. Save [setup_github_issues.sh](https://github.com/Colibri-code/guide/blob/master/scripts/setup_github_issues.sh) to a location on your computer
2. Make sure you are in the directory that the scripted is saved to (e.g., if the script is saved to your desktop, you will probably need to enter the following commands in the terminal:  

  ```sh
  cd ~/Desktop/
  ```
3. Next, labels for all projects (Workflow, estimation, and general) can be imported with

  ```sh
  bash setup_github_issues.sh
  ```
4. You will then be prompted to enter:  
  - Your GitHub username  
  - Your GitHub password (if using 2FA then a [token](https://github.com/settings/tokens) with "repo" permissions is needed) 
  - The project's GitHub repo (expected format is 'owner/repository' e.g. 'Colibri-code/intralinks')
5. Labels for estimated line items codes can be imported with `estimate_codes.sh` 
 1. Run the command with the file path as an argument. e.g.
  ```sh
  estimate_codes.sh labels.txt
  ```

## Import line items
- Use Zapier to import (Make sure the code labels are created first)

## Import issues

Import the standard issues from the repository.
The main README in that repository has instructions.
