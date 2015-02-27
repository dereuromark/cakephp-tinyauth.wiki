# TinyAuth CakePHP plugin
The fast and easy way for user authorization in CakePHP 3.x applications.

NOTE: Docs moved into [repo](https://github.com/dereuromark/cakephp-tinyauth/tree/master/docs).

## Notes
Planned features (not yet available):
- AuthShell for easy CLI access / setup
  * `cake auth [add/remove] [Plugin.prefix/Controller] [action(s)|*] [role(s)|*]`
  * `cake auth add MyAuth.admin/MyAuth myAction admin,mod`
  * `cake auth remove MyAuth.admin/MyAuth myAction admin`
  * automatic cleanup / alphabetical ordering included
  * Maybe some automatic actions retrieval via `cake tiny sync`?
- Web frontend to optionally allow dynamic access rights

## Old docs
Most of the [docs](http://www.dereuromark.de/2011/12/18/tinyauth-the-fastest-and-easiest-authorization-for-cake2/) is still valid, with the exception of the migration changes above.

## Upgrade/Migration guide from 2.x
Coming from the Tools plugin in 2.x, the following changed for the 3.x version:

- We now use tables instead of models, thus the plural version everywhere: `CLASS_USER` is now probably `Users` etc
- Config option `aclModel` is now `aclTable`, and plural `Roles` by default.
- Configure::write()/read() now also expects the plural `Roles` key if you define configure based roles: `$config['Roles'] = ...`
- Since session access is now not static anymore, the Auth class itself as convenience wrapper should not be used anymore. Instead the functionality of it could be used in conjunction with components/helpers. For models the information should be passed in from the controller.
