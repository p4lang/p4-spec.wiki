# Attendees
* Mihai Budiu (VMware)
* Nate Foster (Cornell)
* Chris Dodd (Barefoot)
* Andy Fingerhut (Cisco)
* Calin Cascaval (Barefoot)

# Intrinsic metadata from P4-14 to P4-16

* Issue: https://github.com/p4lang/p4c/issues/1694
* Pull Request: https://github.com/p4lang/p4c/pull/1704

* We reviewed the list of additions to metadata. 

* Two fields, enqueue_tstamp and deflect_on_drop (?) seem to no longer
  be widely used and should perhaps be removed.

* **Action Items:** people interested in this issue should comment on
    the existing issue.

# Overlays

* Pull Request: https://github.com/p4lang/p4-spec/pull/656

* A nice observation, which is recorded in the pull request, is that
  some compilers become simpler if the programmer uses an aligned
  version of the IPv4 header.

* Some people felt that this is something that the compiler should
  handle. Use cases based on union seem more powerful.

* We discussed whether the syntax looks too much like a function call?

* **Action Item:** interested parties should continue to discuss on
    the existing pull request.

# Structure initializers

* Pull Request: https://github.com/p4lang/p4-spec/pull/717

* We discussed separating simple initializers from general expression.

* **Action Item:** interested parties should continue to discuss on
    the existing pull request.

# Signed integer slices

* Pull Request: https://github.com/p4lang/p4-spec/pull/701

* **Action Item:** This is ready to merge.

# Recirculation

* Examples: https://github.com/jafingerhut/p4-guide/blob/master/v1model-special-ops/p414-multiple-resubmit-reasons.p4

* We had an extended discussion of these alternatives.

* **Action Item:** interested parties should discuss these
    alternatives; we should also loop in Steve Ibanez who is thinking
    about how to specify event-driven architectures.

# Next Meeting

* We'll plan to meet after the P4 Workshop on May 6th, 2019