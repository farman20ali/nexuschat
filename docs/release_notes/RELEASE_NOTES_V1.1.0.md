# NexusChat v1.1.0 Release Notes

NexusChat v1.1.0 improves PostgreSQL compatibility and package discoverability while strengthening automated testing across supported platforms.

---

## What's Improved

- Added Windows PostgreSQL DLL path registration for Python 3.8 and newer, improving database startup reliability.
- Added PostgreSQL-backed integration testing to GitHub Actions on Windows, Linux, and macOS.
- Expanded continuous-integration coverage across Python 3.8 through 3.12.
- Improved authentication type compatibility and updated JWT verification typing.
- Updated package metadata, PyPI keywords, classifiers, and project URLs.

## Bug Fixes

- Improved database import and setup handling on Windows systems that have PostgreSQL installed outside the current Python environment.

## Package Improvements

- Confirmed NexusChat version synchronization across project metadata and constants.
- Improved discoverability in package indexes and repository search.

## Package Artifacts

- Standalone client executable: `NexusChat-windows.zip` / `NexusChat-linux.tar.gz`
- PyPI package: `nexuschat-1.1.0-py3-none-any.whl`
