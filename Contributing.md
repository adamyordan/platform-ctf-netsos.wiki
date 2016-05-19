## Naming Conventions

Please refer to PSR

1. [PSR0](https://github.com/php-fig/fig-standards/blob/master/accepted/PSR-0.md)
2. [PSR1](https://github.com/php-fig/fig-standards/blob/master/accepted/PSR-1-basic-coding-standard.md)
3. [PSR2](https://github.com/php-fig/fig-standards/blob/master/accepted/PSR-2-coding-style-guide.md)
4. [PSR3](https://github.com/php-fig/fig-standards/blob/master/accepted/PSR-4-autoloader.md)

## Database Conventions

### Table and field naming

Table and field names MUST be lowercase and use Snake Case.

Table name should use the plural form of the actual real life object it is storing. Like for example, the table name for blog posts should be posts not post.

Primary keys should be named “id” in the table names. While the foreign key it represents in other table should be on singularform_id. (e.g. table: post, primary key: id, foreign key: post_id )

## Reporting Issues

A great way to contribute to the project is to send a detailed report when you encounter an issue. We always appreciate a well-written, thorough bug report, and will thank you for it!

Check that our [ issue database ](https://github.com/adamyordan/PlatformCTFNetsos/issues) doesn't already include that problem or suggestion before submitting an issue. If you find a match, you can use the "subscribe" button to get notified on updates. Do not leave random "+1" or "I have this too" comments, as they only clutter the discussion, and don't help resolving it. However, if you have ways to reproduce the issue or have additional information that may help resolving the issue, please leave a comment.

## Gitflow