# stairCASE Measurement Architecture

## Architecture

### Component Stack

* seL4 instance running on ODROID
	* User space VM
		* Linux instance
			* User space AM
			* UxAS
	* AM VM on seL4 _or_ as CAmkES component
* seL4 Integrity Measurer (seL4IM) 

### Roots of Trust

* RoT for Measurement - UBOOT
* RoT for Reporting - place key
* RoT for Storage - ??

## Places
* Mission Board AM - Appraisal only.  Makes requests of ground station AMs
* seL4 AM - Hashes the seL4 instance at startup and performs runtime integrity measurement.  Potentially the root of trust for measurement.
* Platform AM - Hashes the UVP VM at startup and performs runtime integrity measurement. Is hashed as a part of the seL4IM measurement.
* UVP AM - Hashes the UxAS instance at startup and performs runtime integrity measurement.  Is hashed as a part of the Platform measurement.

## Boot Measurement Story
1. UBOOT starts seL4IM and seL4.  seL4IM hashes seL4 image and stores the measurement.  seL4IM may be a part of UBOOT.  UBOOT has a built-in SHA-256 capbility.
2. seL4 starts and measures Platform as a AM CAmkES component.  seL4 stores the measurement.
3. seL4 starts and measures User Virtual Platform (UVP) as Linux VM. Makes the Platform AM aware of UVP.  Platform AM measures UVP infrastructure and stores the measurement.
4. UVP Linux VM hashes and starts UVP AM.
5. UVP Linux VM hashes and starts UxAS groundstation.  Makes UVP AM aware of UxAS. UVP AM measures UxAS.

## Runtime Measurement Story

1. UVP AM measures UxAS groundstation and serves as interface to mission platform AM
2. Platform AM measures UVP Linux including UVP AM
3. seL4 AM mesures Platform AM and platform infrastructure

## Appraisal Story

* Mission board is aware of the UVP AM and sends requests to it.
* UVP AM is aware of Platform AM and seL4IM and sends requests to them as required by Mission Board requests
* Two kinds of attestation requests
	* Shallow attestation requests invoke UVP AM to measure the application and local platform
	* Deep attestation requests invoke UVP AM to make requests of Platform AM and seL4IM

## Open Questions
* RoT for Storage - where can we put measurements and keys that provides confidentiality and integrity?
	* TrustZone proto-TPM - Need to jack with TrustZone.  Possibly store first measurement here and use CAmkES component for the rest.
	* CAmkES component - Need to store measurements prior to seL4 start
* Hosting and running KIMs - what will our KIMs be and how will they function?
	* LKIM for UVP AM