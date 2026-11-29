Brad's github actions sandbox
=============================


Detecting and escalating stale issues and PRs
---------------------------------------------

Where PRs and Issues are not handled in a timely manner, we'd like these to be auto-detected and for this to be escalated and/or re-assigned for review. :doc:`/explanation/stale-pull-requests/`.

The `stale <https://github.com/actions/stale>`_ GitHub `Action <https://github.com/features/actions>`_ provides a starting point - it is designed to detect, lable and auto-close old issues it can be configured to just label and notify (and not close).

After :doc:`configuring the stale action </how-to/stale-pull-requests/>` is configured (also see :doc:`this explanation </reference/stale-pull-requests/` of some of the settings) the action will run daily (or however often you like) and detect PRs and Issues both going stale and becoming active again.

Points to review:

* I started this test only looking at PRs (so there are specific mentions of PRs and not Issues) and then decided I wanted both to be handled. So some of the docs mention PRs but can be taken to mean both.
* It's possible to cause notifications to be sent by configuring the message with an ``@username`` or ``@organization/team-slug``. In `the workflow yaml file <https://github.com/bjdean-canonical/actions-sandbox/blob/main/.github/workflows/stale.yml>`_ I have included a commented approach which would use multiple configuration of stale which would tag ``@organization/escalation-team-slug`` after longer and longer stale periods. This is probably sufficient.

A sandbox?
----------

This repository is a sandbox. It exists purely for testing and
experimenting.

Its contents may change, move or disappear at any time, without notice.
Some pages may be broken or incomplete, sometimes on purpose, as part of
that testing.

Even so, you are welcome to read along and take anything useful from what I
try out here. Please don't rely on it as a stable or authoritative
reference.

See: `<https://en.wikipedia.org/wiki/Sandbox_(software_development)>`_

.. toctree::
    :maxdepth: 2
    :hidden:

    tutorials/index
    how-to/index
    reference/index
    explanation/index
