Brad's github actions sandbox
=============================

This documentation is a sandbox. It exists purely for testing and
experimenting.

Its contents may change, move or disappear at any time, without notice.
Some pages may be broken or incomplete, sometimes on purpose, as part of
that testing.

Even so, you are welcome to read along and take anything useful from what I
try out here. Please don't rely on it as a stable or authoritative
reference.

See: https://en.wikipedia.org/wiki/Sandbox_(software_development)

Detecting and escalating stale issues and PRs
---------------------------------------------

Where PRs and Issues are not handled in a timely manner, we'd like these to be auto-detected and for this to be escalated and/or re-assigned for review. :doc:`/explanation/stale-pull-requests/`.

The `stale <https://github.com/actions/stale>`_ GitHub `Action <https://github.com/features/actions>`_ provides a starting point - it is designed to detect, lable and auto-close old issues it can be configured to just label and notify (and not close).

After :doc:`configuring the stale action </how-to/stale-pull-requests/>` is configured (also see :doc:`this explanation </reference/stale-pull-requests/` of some of the settings) the action will run daily (or however often you like) and detect PRs and Issues both going stale and becoming active again.

Points to review:

* It's possible to cause notifications to be sent by configuring the message with an ``@username`` or ``@team-name`` but there is not currently a way (I think) to build an escalation plan. If not - this would be a good feature to add and submit.

.. toctree::
    :maxdepth: 2
    :hidden:

    tutorials/index
    how-to/index
    reference/index
    explanation/index
