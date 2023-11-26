# Intro
This page contains instructions for testing the DICOMLogic / Slicer virtualized DICOM Database Prototype.

[Amazon Health Imaging](https://aws.amazon.com/healthimaging/) (AHI) and [generic DICOMweb](https://www.dicomstandard.org/using/dicomweb) interfaces have been tested.  Both can provide secured access high levels of network performance via [http/2](https://en.wikipedia.org/wiki/HTTP/2) access.

## Current status
* This prototype is a work in progress and is subject to change.
* A binary build is available only in a custom build for Linux.  After the release of Slicer 5.6, the plan is to integrate the required code into the Slicer 5.7 source tree and be available in the preview builds.  Assuming all goes well, the required features will be in the Slicer 5.8 release in 2024.

## Prerequisites
* A linux machine capable of running Slicer.  Typically a GPU is required, although software fallbacks should also work.
* Either an AHI or DICOMweb store populated with data.  Current tests in the DICOMLogic package are configured for the GCP DICOMweb implementation.
* The DICOMLogic tests are used for development and must be customized for your local installation environment.

## Testing with AHI
* Set up a linux machine.  The details of this are outside the scope of this page, since there are many options.  If you want to use a cloud, options include AWS EC2 or AppStreaming.  Just be sure the machine is capable of running OpenGL applications in a Linux desktop environment, ideally with a GPU.
* Install [this build](https://s3.amazonaws.com/IsomicsPublic/Slicer-5.5.0-2023-11-15-linux-amd64.tar.gz) of 3D Slicer, which comes with the [ahi_retrieve](https://github.com/aws-samples/aws-healthimaging-samples/tree/main/ahi-batch-image-frame-retrieve) and available for use from  the Slicer Python environment.
* Set the [AWS environment variables](https://docs.aws.amazon.com/cli/latest/userguide/cli-configure-envvars.html) that provide access to your AWI DICOM Store.
* TODO: what script to launch slicer with
  * populating index
  * running 


## Known Issues
* Only Scalar Volumes are currently supported.  This includes the most widely used DICOM instances, such as CT, MRI, PET, and other medical imaging modalities.  Other DICOM, less common, data types such as segmentations or structured reports will not work and may generate errors.
* After loading a volume, an empty dialog box with the title "Processing" may be displayed.  Just close that box.


