## GS Architecture Meeting Notes - 26 April 2019 - 9:30 AM
### Participants
* Ed, Adam, Tj, Michael, Grant
### Agenda
- [x] Discuss groundstation architecture
- [x] Discuss adding variables to Copland
### Notes
#### Ground Station
* Brief the ground station architecture
	* Measurement flow
		* UserAM measures QGroundControl
		* PlatformAM measures Linux kernel running QGroundControl and UserAM
		* seL4AM measures the PlatformAM ::Not necessarily.  As a CAmkES component, PlatformAM has strong separation guarantees::
		* seL4AM reports boot evidence from UBOOT
		* UBOOT stores evidence from early boot
	* Attestation flow
		* UAVAM is asked to appraise ground station and checks appraisal cache
			* Cache hit -> terminate with result stored in cache
			* Cache miss -> send attestation request to ground station
		* UAVAM generates a nonce, creates a request, signs request `[(n,r]uav`
		* UserAM receives attestation request from UAV
			* Validate signature
			* Check QGroundControl attestation cache
				* Cache hit -> terminate with cached evidence
				* Cache miss -> measure QGroundControl and store in cache
			* Check platform attestation cache
				* Cache hit  -> terminate with catched evidence
				* Cache miss -> request attestation from PlatformAM
		* UserAM forwards nonce and request to PlatformAM ::unsure of signature necessity here::
		* PlatformAM receives attestation request from UserAM
			* Measure platform (seL4, etc)
			* request attestation from seL4AM
		* seL4AM receives attestation request and returns stored boot evidence and nonce signed
		* PlatformAM receives attestation from seL4AM and returns received evidence, measurement result, and nonce signed
		* UserAM receives attestation from PlatformAM and returns received evidence, measurement result, and nonce signed
		* UAVAM receives attestation from UserAM
			* Checks UserAM signature
			* Checks nonce
			* Checks QGroundControl measurement
			* Checks PlatformAM evidence
				* Checks PlatformAM signature
				* Checks nonce
				* Checks platform measurement
				* Checks seL4AM evidence
					* Cheks seL4AM signature
					* Checks nonce
					* Checks boot measurement
* Nifty diagram from Tj that captures much of this that I can’t get in any of our documents.
* What should we prove about our attestation managers?
	* Events happen in the correct order
	* Correct measurements are performed
	* Nonces are not reused or exposed
	* Session keys are not reused or exposed
	* Non-interference
#### Variables
* Need for variables in Copland terms
	* Paramterizing terms over place seems quiite sensible for protocol reuse
	* The base Copland term grammar does not include evidence, thus using variables to pass evidence won’t work
	* The base Copland term grammar could support variables whose values are terms allowing reusable libraries
		* Environments of these snippets could be passed using `@p(t)`
		* Environments would be constants and fully calculuated prior to passing
* Need for variables in AM terms
	* Holding dynamically created values like nonces and session keys for appraisal
	* Holding results from attestation protocol execution for later appraisal
	* Calculating intermediate appraisal results
	* Pattern matching

#### Variable Examples

```
do { n <- genNonce ;
     [(e,n’)]p <- @p[n](t);
     return if n=n’ and (check e) then Just true else Nothing }
```

1. Generate a nonce and store in `n`
2. Evaluate term `t` at `p` with initial evidence `n`
3. Match generated evidence with `[(e,n’)]p`
	1. `e` is bound to evidence
	2. `n’` is bound to the returned nonce
	3. `[...]p` is notation that checks the signature of `...` against `p` and causes the match to fail if sig check failes ::the same trick could be applied to decryption without failure::
	4. `return` calculates the value of conjuncting nonce and evidence check returning success (`Just`) or failure (`Nothing`).

Much more going on under the hood here of course.

### Actions
- [ ] Write attestation protocols for CASE example
- [ ] Define what attestation managers do for CASE example
- [ ] Define places and their properties
- [ ] Define variables and how they are used
- [ ] Define appraisal language ::commands, pattern matching, monad::