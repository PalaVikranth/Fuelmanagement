# FuelGlass 4
## Build from your browser
1. Extract this ZIP on Windows. Make a new empty private GitHub repository.
2. Upload the extracted contents including the app and .github folders at the repository root. Commit the files. If .github is skipped, choose Add file > Create new file, enter .github/workflows/build.yml and paste the contents of the extracted build.yml. Commit on the default branch.
3. In Actions select Build FuelGlass APK > Run workflow. Select the default branch and run once. The build uses a standard Linux runner with a 20-minute timeout. Check your included GitHub Actions quota before running.
4. Open the successful run. Under Artifacts download FuelGlass-4-APK within three days. Extract and install FuelGlass-4.apk.
## Important
This debug build is for personal testing. A fresh runner can generate a different debug signing key each time. Export your data to a separate JSON file before updating. If Android rejects a differently signed update, you may need to uninstall the old app, which erases its private data. Import your saved JSON afterward. Use a stable private signing key for ongoing distribution. Never upload a signing key, passwords or personal backup files to your repository.
