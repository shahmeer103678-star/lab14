# lab14
Lab 14 Viva: Off-Chain Credential Integrity and Issue-Date Tampering

Name: Shahmeer Sameer
Semester: 8th
Registration No: 132251130
Course: Introduction to Blockchain
Platform: Kali Linux (VMware)

Summary of the Practical
In this lab I created solution.py in ~/blockchain-labs/lab14 on Kali Linux. The program builds a fictitious certificate (DEMO-001, Introduction to Blockchain, grade Pass, issue date 2026-11-08), adds a random 16-byte nonce, and stores only the SHA-256 commitment, issuer and revoked flag on a demo ledger, keeping the credential itself off-ledger. Verification of the original returned True. Changing the grade to Distinction returned False, and, as the extension, changing the issue date to 2026-11-09 also returned False. After the ledger entry was marked revoked, even the original returned False. The program printed PASS.

Viva Questions and Answers

Q1. What is an off-chain credential?
Answer: The full certificate is kept off the blockchain, for example with the student or university, and only a small commitment (hash) is stored on the ledger.

Q2. Why not store the certificate on-chain?
Answer: Blockchain data is public and permanent. Personal data like grades should not be published, and storing full documents is expensive.

Q3. How is the commitment calculated?
Answer: SHA-256 of the random nonce, a separator '|', and the canonical JSON of the credential (sorted keys, no extra spaces).

Q4. Why add a random nonce?
Answer: Without it, someone could guess likely values (course, grade, date) and test hashes until one matches. The secret random nonce makes guessing impractical.

Q5. Why use canonical JSON?
Answer: The same data must always produce the same bytes. Sorting keys and fixing separators ensures the verifier gets the identical hash.

Q6. What was the required extension?
Answer: issue_date was added to the credential before creating the commitment. A copy with the date changed to 2026-11-09 was created and the code asserts that its verification fails.

Q7. Why did the forged grade fail?
Answer: Changing Pass to Distinction changes the JSON bytes and therefore the SHA-256 digest, so it no longer matches the stored commitment.

Q8. Why did the original fail after revocation?
Answer: Verification checks both the commitment and the revoked flag. Once the issuer revokes the certificate, it is no longer valid even though its data is unchanged.

Q9. Who must hold the nonce?
Answer: The holder of the credential (and the issuer) must keep the nonce and give it to a verifier along with the credential, otherwise the commitment cannot be recomputed.

Q10. What does this model not prove?
Answer: It does not prove that College-A really created the entry. A real system needs the issuer's digital signature or an authenticated ledger entry.

Q11. Give a real use of this idea.
Answer: Universities can issue digital diplomas whose hashes are anchored on a blockchain, so employers can verify a degree without contacting the university, as in Blockcerts.

Q12. What governance questions remain?
Answer: Who may issue, how mistakes are corrected, how revocation is appealed, and how private data is protected must be decided outside the code.

Conclusion
The practical showed how a blockchain can store only a salted commitment to a credential while keeping the data private off-chain. Any change to the grade or issue date broke verification, and revocation made even the original invalid. Real deployments still need issuer signatures and clear governance.
