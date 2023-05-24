**Note: This page is in inverse chronological order - newest events first**
# Phase 2
# 22.05.2023 Meeting Thomas&Titus
* Defining OAuth see [OAuth sequence schema](../drawings)
* Defining the "Feinheiten" about Integritee outlined in the [Integritee schema](../drawings)
* Settling on a project defining schema (see [Blind OAuth schema](../drawings))

# Phase 1
# 24.04.2023 Meeting Marcelo&Titus
* Update about workings
* Make an OAuth implementation to serve as an example
   * Handy prototype for later
* Timesheet can be found [here]()

# 17.04.23 Meeting Thomas&Titus
* Talk about Remote development on devSGX
* CLion maybe(?)
* Usage of the worker with specifics about the implementation

# 03.04.2023 Meeting Thomas&Titus
* Decision to fork worker
   * Look at [MA](https://github.com/scs/ma-thesis-no-data-collection/tree/main/enclave-runtime) especially the [`Enclave.edl`](https://github.com/scs/ma-thesis-no-data-collection/blob/main/enclave-runtime/Enclave.edl)
* Create a Service inside worker
* Figured out SSH issue to connect to sgx server

# 20.03.2023 Meeting Thomas&Titus
* Teaclave
   * Make an example work
* Shift focus towards Integritee
   * How did the master student work
   * Look at [this](https://github.com/apache/incubator-teaclave-sgx-sdk/blob/master/samplecode/hello-rust/enclave/Enclave.edl)
   * Don't look too far into the details
* A working example is a good step
* Discussion about **Why TEE?** Summary can be found [here](why-tee)
* Rework on Schema necessary
   * Add Remote Attestation
   * Service should be inside Enclave
   * Worker instead of IN

# 13.03.2023 Meeting Marcelo&Titus
* I prefer to use Integritee and their implementation of the worker because it's easier once I'm working on site
  * They know it, it's almost in-house, the contacts are there
  * Comparative study is irrelevant
    * Ok but I still want to ask Jämes
* I have an SGX component on my processor at home, is it ok if I come to STI only for the lesson?
    * Ok
* Specification V3 for next week
    * Ok
* Setup tracking wiki on here (https://github.com/scs/ba-thesis-oauth-tee)
    * DOING


# 06.03.2023 Meeting Thomas&Titus
* Sharing info on situation
* Links to look at (teaclave etc...)
* Small administrative information

# 20.02.2023 Kickoff
* Introducing members
* Talking about the tools
  * Choice is open between Twine and Integritee
    * Twine is used to run WebASM inside an enclave
    * Integritee is a "nearly" in-house worker node for running Rust on an enclave
