05.04.2017

`danger` has started to fail with `'find_merge_base': Cannot find a merge base between danger_base and danger_head` on pull requests. To workaround this error we rolled back to last working version 4.3.1

Commits: [f0db7759d](https://github.com/php-coder/mystamps/commit/f0db7759d092331d104c832f2a8f56c001b48feb), [ad3a23e31](https://github.com/php-coder/mystamps/commit/ad3a23e312d8450dc80ff3b3ee0221eddfe42f43)

Issue: https://github.com/danger/danger/issues/768

***

TODO: sed & TravisCI issue

***

30.09.2016

Deploy to prod with ansible has started to fail with `{"assertion": "war_file.stat.exists", "changed": false, "evaluated_to": false, "failed": true}` To workaround this error we rolled back to last working version 2.1.1.0

Commit: [fc72d3b93](https://github.com/php-coder/mystamps/commit/fc72d3b931903033c004cf0fad8dd849ab3816a5)

Issue: https://github.com/ansible/ansible-modules-core/issues/5115
