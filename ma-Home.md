# stairCASE Measurement Architecture

## Architecture

* seL4 instance running on ODROID
	* User space VM
		* Linux instance
			* User space AM
			* UxAS
	* AM VM on seL4 _or_ as CAmkES component
* seL4 Integrity Measurer (seL4IM)

## Places
* Mission Board - Appraisal only.  Makes requests of ground station AMs
* seL4IM - Hashes the seL4 instance at startup and performs runtime integrity measurement.  Potentially the root of trust for measurement.
* Platform AM - Hashes the UVP VM at startup and performs runtime integrity measurement. Is hashed as a part of the seL4IM measurement.
* UVP AM - Haskes the UxAS instance at startup and performs runtime integrity measurement.  Is hashed as a part of the Platform measurement.

## Boot Measurement Story
1. UBOOT starts seL4IM and seL4.  seL4IM measures seL4 image.
2. seL4 starts platform AM as VM _or_ CAmkES component
3. seL4 starts User Virtual Platform (UVP) as Linux VM. Makes the Platform AM aware of UVP.  Platform AM measures UVP
4. UVP Linux VM starts UVP AM and UxAS.  Makes UVP AM aware of UxAS. UVP AM measures UxAS

## Runtime Measurement Story

## Appraisal Story

* Mission board is aware of the UVP AM and sends requests to it.
* UVP AM is aware of Platform AM and seL4IM and sends requests to them as required by Mission Board requests
* Two kinds of attestation requests
	* Shallow attestation requests invoke UVP AM to measure the application and local platform
	* Deep attestation requests invoke UVP AM to make requests of Platform AM and seL4IM


	![Architecture](./architecture.pdf)
