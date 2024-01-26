## iOS Build failed
### ARM64 branch out of range (-135091044 max is +/-128MB)
The error message "ARM64 branch out of range" indicates that a branch instruction in your code is attempting to jump to a location that is too far away, and it exceeds the allowed range.

This is due to the large size of the Pangle library. You can choose one of the following solutions:
- Enable "Packaging For Distribution" in the project settings. This will activate the necessary code optimizations, and packaging will be successful.
- Exclude the Pangle Ad Adapter from the build. We recommend excluding all adapters during development and activating the ad test mode. This will speed up the build time and allow for proper ad testing in the application.