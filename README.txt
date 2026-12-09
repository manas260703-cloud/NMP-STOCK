NMP STOCK - Windows build project

This project is configured to create two separate Windows installers:
- ia32: 32-bit Windows (intended for Windows 7 SP1 32-bit; must be tested on the target PC)
- x64: 64-bit Windows (Windows 10 64-bit)

IMPORTANT COMPATIBILITY NOTES
- Electron 22 is used because Electron 23 and later dropped Windows 7 support.
- Electron 22 is obsolete and no longer receives security updates. This app should be used offline and should not browse arbitrary websites.
- The generated installers have not been tested on the user's actual PC. Test the ia32 installer on Windows 7 SP1 32-bit before relying on it.
- The HTML app's local data is stored in the app's local browser storage. Use the app's Backup/Restore feature regularly. Reinstalling or moving PCs may require restoring a backup.

Cloud build instructions (GitHub Actions):
1. Create a new GitHub repository.
2. Extract this ZIP and upload all its contents to the repository, including the hidden .github/workflows/build.yml file.
3. Open the repository's Actions tab.
4. Select "Build NMP STOCK Windows installers".
5. Press "Run workflow" and wait for both jobs to finish.
6. Open the completed workflow run. Download artifacts named NMP-STOCK-Windows-ia32 and NMP-STOCK-Windows-x64.
7. Extract each artifact ZIP. Install the matching EXE on the matching Windows PC.

This ZIP is source/build configuration, not a ready-made EXE installer. Cloud build requires a GitHub account and internet access during the build. The resulting app can run offline after installation.
