# Section 9 Response

arXiv:2610.35835, I-HITL: Inalienable Human-in-the-Loop (Breckenridge, Vilardell, Wang, Zhang, Juels; Cornell Tech, Yale, IC3). Revised October 30, 2026.

## The open problem (Section 9)

The paper's open problems section asks for: "such work would begin by establishing a local service S isolated from the agent, e.g., in a hardware enclave, with a trusted entity T likewise outside the agent's reach."

## What FinalBoss shipped

- eBPF gate at ring zero. It runs in the Linux kernel, below the agent, not inside the agent's process.
- No receipt, no run. In the public gate run of November 18, 2026, 501 connections went through and none without an ALLOW receipt first, and all 1,221 refusals left a signed receipt (github.com/805-ai/finalboss-gate-check).
- In build 7.1, ALLOW receipts are signed with Ed25519 and ML-DSA-87. The post-quantum signature adds about 3 ms to a 10.5 ms median connection (16.5 ms p99). Kernel refusal receipts are signed with Ed25519 (github.com/805-ai/finalboss-71-proof).
- Fail-closed. If the gate cannot sign, the action does not execute.
- VoltageGPU ran voltage-verify 0.2.3 on all 29 attestation bundles from FinalBoss's October 27 runs. All 29 returned VERIFIED. SHA256SUMS.txt at bundles/SHA256SUMS.txt is the fingerprint for every file. Ring zero run at bundles/ring_zero_20261027T172151Z (phase D smoke, phase E long run).
- 36 patents filed pro se. 19/240,581 allowed on first action September 29, 2026 (examiner Sangseok Park, Art Unit 2499). PCT paid on the spine (19/770,293).

## Why this answers Section 9

The paper proves software approval channels co-residing with the agent fail in principle (Theorem 4) and in practice (Section 3). Countersign moves approval to a phone enclave but still fails when the agent reaches stored credentials or an authenticated browser session. FinalBoss does not move approval. It moves enforcement below the model entirely: kernel-level, signed, hash-chained, independently re-verifiable by a third party who was not in the room.

## Verify yourself

git clone https://github.com/805-ai/finalboss-attestation-proof
cd finalboss-attestation-proof
# check bundles/SHA256SUMS.txt against every file in bundles/

## Contact

Abraham Manzano, Founder & CEO, FinalBoss Technology Inc.
abraham@finalbosstech.com
finalbosstech.com
