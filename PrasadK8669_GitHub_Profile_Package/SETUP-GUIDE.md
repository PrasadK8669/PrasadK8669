# Setup guide — PrasadK8669

## 1. Create the profile repository
Create a **public** GitHub repository named exactly `PrasadK8669`.

## 2. Upload these files to its root
- `README.md`
- `assets/profile-banner.svg`
- `.github/workflows/snake.yml`

Keep the folder structure unchanged. The repository name must exactly match your username for the profile README to appear.

## 3. Personalize links
- Replace `YOUR_EMAIL` in `README.md` with an email address you want public, or remove the email badge.
- Replace the LinkedIn URL with your actual LinkedIn profile.
- Check each project description and remove technologies/features that are not in the current implementation.
- Add links to each project repository once confirmed.

## 4. Enable the contribution snake
The workflow file is `.github/workflows/snake.yml`.
1. Open the profile repository on GitHub.
2. Select **Actions** and enable workflows if prompted.
3. Open **Generate contribution snake** and select **Run workflow**.
4. After it succeeds, the `output` branch should be created.
5. The snake image in the README will then load.

The workflow also runs daily. If GitHub blocks workflow permissions, open Settings → Actions → General and allow the workflow to create and approve pull requests / write repository contents as required. The workflow above requests `contents: write`.

## 5. Check statistics
Stats cards are served by third-party services and may occasionally be unavailable or rate-limited. They are not official GitHub analytics. Your GitHub contribution graph depends on your actual qualifying contributions and contribution settings.

## 6. Final quality check
- Confirm your repository is public.
- Preview the README on GitHub.
- Confirm all project names and descriptions are accurate.
- Add screenshots, setup instructions and a clear README to each project repository.
