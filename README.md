# DEPTH. for iPhone

Experimental stereo viewer for the original XREAL Air. Choose local photos and videos on iPhone and use the phone as a motion pointer or trackpad. The app can estimate depth on device and display a side-by-side pair.

## Build

The GitHub Actions workflow targets a physical iPhone with the Xcode 27 standard runner. It fetches the Core ML model from Apple and checks its SHA-256 before compilation. No Apple signing credentials are required in the repository. The workflow packages an unsigned IPA for local signing. A successful build does not establish compatibility with any particular glasses or firmware.

## First test

Connect the glasses by USB-C, enable 3D on the glasses and choose **Test**. Check for a 3840 × 1080 output and verify L in the left eye and R in the right. Hold the touch surface to recenter. Choose Trackpad if motion input is unavailable.

The repository contains application code and a synthetic calibration video. The app processes selected media locally. Do not commit personal media, signing certificates or credentials.

## Model

Depth Anything V2 Small by Lihe Yang et al., Apple Core ML FP16 distribution, Apache 2.0. See [Apple's model catalog](https://developer.apple.com/machine-learning/models/) and the included license.
