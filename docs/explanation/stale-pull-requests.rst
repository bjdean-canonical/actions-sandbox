Why alert on stale pull requests?
=================================

An inactive pull request can need a reviewer, a decision, or an update from
its author. A visible label and a comment prompt people or organisation teams to
investigate.

While the action includes configuration to automatically close items after some
time (which may be a useful mechanism in many projects where this means a
maintainer knows they can leave low-priority items to auto-close rather than
spending their time clicking and closing) that is not the intent for my
investigation. I would like all stale items to be escalated for direct review.

The action uses GitHub activity to detect inactivity, not the actual state of
the work. There is no validation of the type of activity (ie. an ``ack`` message
will reset back to non-stale) which allows the people managing the repository
to decide what activity means.

See the `action documentation <https://github.com/actions/stale/tree/v11.0.0>`_
for the detailed lifecycle.
