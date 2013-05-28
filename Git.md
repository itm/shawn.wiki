## Option <code>--git-version</code> 

Shawn provides option <code>--git-version</code> to help git users manage their simulations.

If you compile Shawn from a git repository and have a Python interpreter available at compile time the SHA1 of the current commit will be compiled into the executable. It will also be marked as "unstaged" (difference to index) or "uncommitted" (index not clean) if not all workfiles are committed during compilation. In other cases (no git repository, no Python available) a diagnostic message will be inserted instead.

Option <code>--git-version</code> makes Shawn print that message and exit immediately.
