Stale pull request workflow reference
=====================================

The repository workflow is ``.github/workflows/stale.yml``. For the complete
list and semantics of inputs, permissions, and outputs, see the
`actions/stale v11 documentation <https://github.com/actions/stale/tree/v11.0.0>`_.

I started with this configuration - focused on PRs but not Issues - but then realised I wanted the same logic to apply for both. Note (as per the example below) it's possible to configure this action to manage PRs and Issues differently:

.. list-table::
   :header-rows: 1

   * - Setting
     - Repository policy
   * - Scheduled
     - ``cron: '17 3 * * *``; also manually dispatchable
   * - ``days-before-pr-stale``
     - 30 days of inactivity
   * - ``days-before-issue-stale``
     - ``-1``: do not mark issues stale
   * - ``days-before-close``
     - ``-1``: disable automatic closure
   * - ``days-before-pr-close``
     - ``-1``: explicitly disable PR closure
   * - ``stale-pr-label``
     - ``stale``
   * - ``remove-pr-stale-when-updated``
     - ``true``
   * - ``stale-pr-message``
     - Request a review; state that no auto-close occurs

Having realised I wanted to handle both PRs and Issues the same, I found the action handily includes inclusive config options so you do not need to repeat your config options:

.. list-table::
   :header-rows: 1

   * - Setting
     - Repository policy
   * - Scheduled
     - ``cron: '17 3 * * *``; also manually dispatchable
   * - ``days-before-stale``
     - 30 days of inactivity
   * - ``days-before-close``
     - ``-1``: disable automatic closure
   * - ``remove-stale-when-updated``
     - ``true``
   * - ``stale-pr-label``
     - ``stale``
   * - ``stale-issue-label``
     - ``stale``
   * - ``stale-pr-message``
     - Request a review; state that no auto-close occurs
   * - ``stale-issue-message``
     - Request a review; state that no auto-close occurs

