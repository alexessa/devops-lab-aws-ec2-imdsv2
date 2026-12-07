# Submission

Fork URL: <!-- paste the URL of your fork here -->

## Files to commit

- [ ] `notes.md` with your commands and what you saw (optional)

## Questions

Answer in your own words. Where a question asks for output, paste it in a code block.

### Q1. Paste the command and the (redacted) output that fetched the role credentials from `169.254.169.254` with IMDSv1. Which three values did you get and what could you do with them from your laptop?

**Your answer:**

WIth the 3 values that was fetched from IMDSv1 I got all I need to be able to execute everything with server access which is what I assume would be root access.

### Q2. Paste the `aws ec2 modify-instance-metadata-options` you used and the failed request afterwards. What is different about an IMDSv2 request, and why does a simple SSRF bug usually fail against it?

**Your answer:**

aws ec2 modify-instance-metadata-options --instance-id i-07c2a81cf98d9ec91 \
  --http-tokens required --http-put-response-hop-limit 1 --http-endpoint enabled

This is due to the fact that IMDSv2 requests require a session token obtained from a PUT request before actually utilizing a GET requests so it's much more secure against the simple SSRF bug.

### Q3. Paste the output of `./verify.sh`. It must end with **ALL CHECKS PASSED**.

**Your answer:**

Your handle (from your IAM user name): mark
== The server ==
PASS  one running server tagged lab=aws-ec2-imdsv2 and student=mark
PASS  IMDSv2 is REQUIRED (HttpTokens = required)
PASS  the hop limit is 1 (a container or a proxy one hop away cannot reach the metadata service)
PASS  the metadata service is still enabled (the role must keep working)
PASS  a role is attached through an instance profile
PASS  the role has no AWS managed policy (the broad AmazonS3ReadOnlyAccess is gone)
PASS  any permission it still has is narrow: no '*' in actions or resources (an empty policy is fine)
PASS  SSH (22) is allowed from one /32 address only
PASS  only ports 22 and 80 are open
== The attack, from inside the server ==
PASS  IMDSv1 (a plain GET, the way an SSRF bug makes it) is refused with 401
PASS  IMDSv2 (PUT for a token, then GET with the token) still works: 200
PASS  Clippy still answers on port 80

ALL CHECKS PASSED (12/12)

### Q4. **Tear down.** Paste the output of `./verify-teardown.sh`. It must end with **TEARDOWN VERIFIED**.

**Your answer:**

Checking account 686699774218, region us-east-1, handle mark
PASS  no running or stopped server tagged lab=aws-ec2-imdsv2 and student=mark
PASS  no security group clippy-imds-mark
PASS  no key pair clippy-imds-mark
PASS  no role or instance profile clippy-imds-role-mark
PASS  no clippy-imds.pem file left

TEARDOWN VERIFIED (5/5) in account 686699774218
