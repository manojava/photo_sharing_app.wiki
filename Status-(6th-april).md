=> In test/model/pictures_test.rb
```````````````````````````
require 'test_helper'

class PictureTest < ActiveSupport::TestCase
   test "the truth" do
     assert true
   end
end
`````````````````````````

To run the test cases,
```````````````````````
$ bin/rake test test/models/article_test.rb

rake aborted!
ActiveRecord::NoDatabaseError: FATAL:  role "manojava" does not exist
/home/manojava/.rvm/gems/ruby-2.2.0/gems/activerecord-4.2.1/lib/active_record/connection_adapters/postgresql_adapter.rb:661:in `rescue in connect'
/home/manojava/.rvm/gems/ruby-2.2.0/gems/activerecord-4.2.1/lib/active_record/connection_adapters/postgresql_adapter.rb:651:in `connect'
/home/manojava/.rvm/gems/ruby-2.2.0/gems/activerecord-4.2.1/lib/active_record/connection_adapters/postgresql_adapter.rb:242:in `initialize'
/home/manojava/.rvm/gems/ruby-2.2.0/gems/activerecord-4.2.1/lib/active_record/connection_adapters/postgresql_adapter.rb:44:in `new'
/home/manojava/.rvm/gems/ruby-2.2.0/gems/activerecord-4.2.1/lib/active_record/connection_adapters/postgresql_adapter.rb:44:in `postgresql_connection'
/home/manojava/.rvm/gems/ruby-2.2.0/gems/activerecord-4.2.1/lib/active_record/connection_adapters/abstract/connection_pool.rb:438:in `new_connection'
/home/manojava/.rvm/gems/ruby-2.2.0/gems/activerecord-4.2.1/lib/active_record/connection_adapters/abstract/connection_pool.rb:448:in `checkout_new_connection'
/home/manojava/.rvm/gems/ruby-2.2.0/gems/activerecord-4.2.1/lib/active_record/connection_adapters/abstract/connection_pool.rb:422:in `acquire_connection'
/home/manojava/.rvm/gems/ruby-2.2.0/gems/activerecord-4.2.1/lib/active_record/connection_adapters/abstract/connection_pool.rb:349:in `block in checkout'
/home/manojava/.rvm/gems/ruby-2.2.0/gems/activerecord-4.2.1/lib/active_record/connection_adapters/abstract/connection_pool.rb:348:in `checkout'
/home/manojava/.rvm/gems/ruby-2.2.0/gems/activerecord-4.2.1/lib/active_record/connection_adapters/abstract/connection_pool.rb:263:in `block in connection'
/home/manojava/.rvm/gems/ruby-2.2.0/gems/activerecord-4.2.1/lib/active_record/connection_adapters/abstract/connection_pool.rb:262:in `connection'
/home/manojava/.rvm/gems/ruby-2.2.0/gems/activerecord-4.2.1/lib/active_record/connection_adapters/abstract/connection_pool.rb:567:in `retrieve_connection'
/home/manojava/.rvm/gems/ruby-2.2.0/gems/activerecord-4.2.1/lib/active_record/connection_handling.rb:113:in `retrieve_connection'
/home/manojava/.rvm/gems/ruby-2.2.0/gems/activerecord-4.2.1/lib/active_record/connection_handling.rb:87:in `connection'
/home/manojava/.rvm/gems/ruby-2.2.0/gems/activerecord-4.2.1/lib/active_record/migration.rb:854:in `needs_migration?'
/home/manojava/.rvm/gems/ruby-2.2.0/gems/activerecord-4.2.1/lib/active_record/migration.rb:397:in `load_schema_if_pending!'
/home/manojava/.rvm/gems/ruby-2.2.0/gems/activerecord-4.2.1/lib/active_record/migration.rb:412:in `block in maintain_test_schema!'
/home/manojava/.rvm/gems/ruby-2.2.0/gems/activerecord-4.2.1/lib/active_record/migration.rb:640:in `suppress_messages'
/home/manojava/.rvm/gems/ruby-2.2.0/gems/activerecord-4.2.1/lib/active_record/migration.rb:417:in `method_missing'
/home/manojava/.rvm/gems/ruby-2.2.0/gems/activerecord-4.2.1/lib/active_record/migration.rb:412:in `maintain_test_schema!'
/home/manojava/.rvm/gems/ruby-2.2.0/gems/railties-4.2.1/lib/rails/test_help.rb:19:in `<top (required)>'
/home/manojava/.rvm/gems/ruby-2.2.0/gems/activesupport-4.2.1/lib/active_support/dependencies.rb:274:in `require'
/home/manojava/.rvm/gems/ruby-2.2.0/gems/activesupport-4.2.1/lib/active_support/dependencies.rb:274:in `block in require'
/home/manojava/.rvm/gems/ruby-2.2.0/gems/activesupport-4.2.1/lib/active_support/dependencies.rb:240:in `load_dependency'
/home/manojava/.rvm/gems/ruby-2.2.0/gems/activesupport-4.2.1/lib/active_support/dependencies.rb:274:in `require'
/home/manojava/photo_sharing_app/test/test_helper.rb:3:in `<top (required)>'
/home/manojava/.rvm/gems/ruby-2.2.0/gems/activesupport-4.2.1/lib/active_support/dependencies.rb:274:in `require'
/home/manojava/.rvm/gems/ruby-2.2.0/gems/activesupport-4.2.1/lib/active_support/dependencies.rb:274:in `block in require'
/home/manojava/.rvm/gems/ruby-2.2.0/gems/activesupport-4.2.1/lib/active_support/dependencies.rb:240:in `load_dependency'
/home/manojava/.rvm/gems/ruby-2.2.0/gems/activesupport-4.2.1/lib/active_support/dependencies.rb:274:in `require'
/home/manojava/.rvm/gems/ruby-2.2.0/gems/railties-4.2.1/lib/rails/test_unit/sub_test_task.rb:114:in `block (3 levels) in define'
/home/manojava/.rvm/gems/ruby-2.2.0/gems/railties-4.2.1/lib/rails/test_unit/sub_test_task.rb:114:in `each'
/home/manojava/.rvm/gems/ruby-2.2.0/gems/railties-4.2.1/lib/rails/test_unit/sub_test_task.rb:114:in `block (2 levels) in define'
/home/manojava/.rvm/gems/ruby-2.2.0/gems/railties-4.2.1/lib/rails/test_unit/sub_test_task.rb:113:in `each'
/home/manojava/.rvm/gems/ruby-2.2.0/gems/railties-4.2.1/lib/rails/test_unit/sub_test_task.rb:113:in `block in define'
/home/manojava/.rvm/gems/ruby-2.2.0/gems/railties-4.2.1/lib/rails/test_unit/sub_test_task.rb:31:in `create_and_run_single_test'
/home/manojava/.rvm/gems/ruby-2.2.0/gems/railties-4.2.1/lib/rails/test_unit/sub_test_task.rb:17:in `invoke_rake_task'
/home/manojava/.rvm/gems/ruby-2.2.0/gems/railties-4.2.1/lib/rails/test_unit/testing.rake:8:in `block in <top (required)>'
/home/manojava/.rvm/gems/ruby-2.2.0/gems/activesupport-4.2.1/lib/active_support/dependencies.rb:268:in `load'
/home/manojava/.rvm/gems/ruby-2.2.0/gems/activesupport-4.2.1/lib/active_support/dependencies.rb:268:in `block in load'
/home/manojava/.rvm/gems/ruby-2.2.0/gems/activesupport-4.2.1/lib/active_support/dependencies.rb:240:in `load_dependency'
/home/manojava/.rvm/gems/ruby-2.2.0/gems/activesupport-4.2.1/lib/active_support/dependencies.rb:268:in `load'
-e:1:in `<main>'
PG::ConnectionBad: FATAL:  role "manojava" does not exist
/home/manojava/.rvm/gems/ruby-2.2.0/gems/activerecord-4.2.1/lib/active_record/connection_adapters/postgresql_adapter.rb:651:in `initialize'
/home/manojava/.rvm/gems/ruby-2.2.0/gems/activerecord-4.2.1/lib/active_record/connection_adapters/postgresql_adapter.rb:651:in `new'
/home/manojava/.rvm/gems/ruby-2.2.0/gems/activerecord-4.2.1/lib/active_record/connection_adapters/postgresql_adapter.rb:651:in `connect'
/home/manojava/.rvm/gems/ruby-2.2.0/gems/activerecord-4.2.1/lib/active_record/connection_adapters/postgresql_adapter.rb:242:in `initialize'
/home/manojava/.rvm/gems/ruby-2.2.0/gems/activerecord-4.2.1/lib/active_record/connection_adapters/postgresql_adapter.rb:44:in `new'
/home/manojava/.rvm/gems/ruby-2.2.0/gems/activerecord-4.2.1/lib/active_record/connection_adapters/postgresql_adapter.rb:44:in `postgresql_connection'
/home/manojava/.rvm/gems/ruby-2.2.0/gems/activerecord-4.2.1/lib/active_record/connection_adapters/abstract/connection_pool.rb:438:in `new_connection'
/home/manojava/.rvm/gems/ruby-2.2.0/gems/activerecord-4.2.1/lib/active_record/connection_adapters/abstract/connection_pool.rb:448:in `checkout_new_connection'
/home/manojava/.rvm/gems/ruby-2.2.0/gems/activerecord-4.2.1/lib/active_record/connection_adapters/abstract/connection_pool.rb:422:in `acquire_connection'
/home/manojava/.rvm/gems/ruby-2.2.0/gems/activerecord-4.2.1/lib/active_record/connection_adapters/abstract/connection_pool.rb:349:in `block in checkout'
/home/manojava/.rvm/gems/ruby-2.2.0/gems/activerecord-4.2.1/lib/active_record/connection_adapters/abstract/connection_pool.rb:348:in `checkout'
/home/manojava/.rvm/gems/ruby-2.2.0/gems/activerecord-4.2.1/lib/active_record/connection_adapters/abstract/connection_pool.rb:263:in `block in connection'
/home/manojava/.rvm/gems/ruby-2.2.0/gems/activerecord-4.2.1/lib/active_record/connection_adapters/abstract/connection_pool.rb:262:in `connection'
/home/manojava/.rvm/gems/ruby-2.2.0/gems/activerecord-4.2.1/lib/active_record/connection_adapters/abstract/connection_pool.rb:567:in `retrieve_connection'
/home/manojava/.rvm/gems/ruby-2.2.0/gems/activerecord-4.2.1/lib/active_record/connection_handling.rb:113:in `retrieve_connection'
/home/manojava/.rvm/gems/ruby-2.2.0/gems/activerecord-4.2.1/lib/active_record/connection_handling.rb:87:in `connection'
/home/manojava/.rvm/gems/ruby-2.2.0/gems/activerecord-4.2.1/lib/active_record/migration.rb:854:in `needs_migration?'
/home/manojava/.rvm/gems/ruby-2.2.0/gems/activerecord-4.2.1/lib/active_record/migration.rb:397:in `load_schema_if_pending!'
/home/manojava/.rvm/gems/ruby-2.2.0/gems/activerecord-4.2.1/lib/active_record/migration.rb:412:in `block in maintain_test_schema!'
/home/manojava/.rvm/gems/ruby-2.2.0/gems/activerecord-4.2.1/lib/active_record/migration.rb:640:in `suppress_messages'
/home/manojava/.rvm/gems/ruby-2.2.0/gems/activerecord-4.2.1/lib/active_record/migration.rb:417:in `method_missing'
/home/manojava/.rvm/gems/ruby-2.2.0/gems/activerecord-4.2.1/lib/active_record/migration.rb:412:in `maintain_test_schema!'
/home/manojava/.rvm/gems/ruby-2.2.0/gems/railties-4.2.1/lib/rails/test_help.rb:19:in `<top (required)>'
/home/manojava/.rvm/gems/ruby-2.2.0/gems/activesupport-4.2.1/lib/active_support/dependencies.rb:274:in `require'
/home/manojava/.rvm/gems/ruby-2.2.0/gems/activesupport-4.2.1/lib/active_support/dependencies.rb:274:in `block in require'
/home/manojava/.rvm/gems/ruby-2.2.0/gems/activesupport-4.2.1/lib/active_support/dependencies.rb:240:in `load_dependency'
/home/manojava/.rvm/gems/ruby-2.2.0/gems/activesupport-4.2.1/lib/active_support/dependencies.rb:274:in `require'
/home/manojava/photo_sharing_app/test/test_helper.rb:3:in `<top (required)>'
/home/manojava/.rvm/gems/ruby-2.2.0/gems/activesupport-4.2.1/lib/active_support/dependencies.rb:274:in `require'
/home/manojava/.rvm/gems/ruby-2.2.0/gems/activesupport-4.2.1/lib/active_support/dependencies.rb:274:in `block in require'
/home/manojava/.rvm/gems/ruby-2.2.0/gems/activesupport-4.2.1/lib/active_support/dependencies.rb:240:in `load_dependency'
/home/manojava/.rvm/gems/ruby-2.2.0/gems/activesupport-4.2.1/lib/active_support/dependencies.rb:274:in `require'
/home/manojava/.rvm/gems/ruby-2.2.0/gems/railties-4.2.1/lib/rails/test_unit/sub_test_task.rb:114:in `block (3 levels) in define'
/home/manojava/.rvm/gems/ruby-2.2.0/gems/railties-4.2.1/lib/rails/test_unit/sub_test_task.rb:114:in `each'
/home/manojava/.rvm/gems/ruby-2.2.0/gems/railties-4.2.1/lib/rails/test_unit/sub_test_task.rb:114:in `block (2 levels) in define'
/home/manojava/.rvm/gems/ruby-2.2.0/gems/railties-4.2.1/lib/rails/test_unit/sub_test_task.rb:113:in `each'
/home/manojava/.rvm/gems/ruby-2.2.0/gems/railties-4.2.1/lib/rails/test_unit/sub_test_task.rb:113:in `block in define'
/home/manojava/.rvm/gems/ruby-2.2.0/gems/railties-4.2.1/lib/rails/test_unit/sub_test_task.rb:31:in `create_and_run_single_test'
/home/manojava/.rvm/gems/ruby-2.2.0/gems/railties-4.2.1/lib/rails/test_unit/sub_test_task.rb:17:in `invoke_rake_task'
/home/manojava/.rvm/gems/ruby-2.2.0/gems/railties-4.2.1/lib/rails/test_unit/testing.rake:8:in `block in <top (required)>'
/home/manojava/.rvm/gems/ruby-2.2.0/gems/activesupport-4.2.1/lib/active_support/dependencies.rb:268:in `load'
/home/manojava/.rvm/gems/ruby-2.2.0/gems/activesupport-4.2.1/lib/active_support/dependencies.rb:268:in `block in load'
/home/manojava/.rvm/gems/ruby-2.2.0/gems/activesupport-4.2.1/lib/active_support/dependencies.rb:240:in `load_dependency'
/home/manojava/.rvm/gems/ruby-2.2.0/gems/activesupport-4.2.1/lib/active_support/dependencies.rb:268:in `load'
/home/manojava/.rvm/gems/ruby-2.2.0/gems/spring-1.3.3/lib/spring/command_wrapper.rb:40:in `call'
/home/manojava/.rvm/gems/ruby-2.2.0/gems/spring-1.3.3/lib/spring/application.rb:183:in `block in serve'
/home/manojava/.rvm/gems/ruby-2.2.0/gems/spring-1.3.3/lib/spring/application.rb:156:in `fork'
/home/manojava/.rvm/gems/ruby-2.2.0/gems/spring-1.3.3/lib/spring/application.rb:156:in `serve'
/home/manojava/.rvm/gems/ruby-2.2.0/gems/spring-1.3.3/lib/spring/application.rb:131:in `block in run'
/home/manojava/.rvm/gems/ruby-2.2.0/gems/spring-1.3.3/lib/spring/application.rb:125:in `loop'
/home/manojava/.rvm/gems/ruby-2.2.0/gems/spring-1.3.3/lib/spring/application.rb:125:in `run'
/home/manojava/.rvm/gems/ruby-2.2.0/gems/spring-1.3.3/lib/spring/application/boot.rb:18:in `<top (required)>'
-e:1:in `<main>'
Tasks: TOP => test:single
(See full trace by running task with --trace)
````````````````````````````````````````

=>If existing migrations required modifications, the test database needs to
be rebuilt. This can be done by executing bin/rake db:test:prepare.

``````````````````````````````````````
rake aborted!
ActiveRecord::NoDatabaseError: FATAL:  role "manojava" does not exist
/home/manojava/.rvm/gems/ruby-2.2.0/gems/activerecord-4.2.1/lib/active_record/connection_adapters/postgresql_adapter.rb:661:in `rescue in connect'
/home/manojava/.rvm/gems/ruby-2.2.0/gems/activerecord-4.2.1/lib/active_record/connection_adapters/postgresql_adapter.rb:651:in `connect'
/home/manojava/.rvm/gems/ruby-2.2.0/gems/activerecord-4.2.1/lib/active_record/connection_adapters/postgresql_adapter.rb:242:in `initialize'
/home/manojava/.rvm/gems/ruby-2.2.0/gems/activerecord-4.2.1/lib/active_record/connection_adapters/postgresql_adapter.rb:44:in `new'
/home/manojava/.rvm/gems/ruby-2.2.0/gems/activerecord-4.2.1/lib/active_record/connection_adapters/postgresql_adapter.rb:44:in `postgresql_connection'
/home/manojava/.rvm/gems/ruby-2.2.0/gems/activerecord-4.2.1/lib/active_record/connection_adapters/abstract/connection_pool.rb:438:in `new_connection'
/home/manojava/.rvm/gems/ruby-2.2.0/gems/activerecord-4.2.1/lib/active_record/connection_adapters/abstract/connection_pool.rb:448:in `checkout_new_connection'
/home/manojava/.rvm/gems/ruby-2.2.0/gems/activerecord-4.2.1/lib/active_record/connection_adapters/abstract/connection_pool.rb:422:in `acquire_connection'
/home/manojava/.rvm/gems/ruby-2.2.0/gems/activerecord-4.2.1/lib/active_record/connection_adapters/abstract/connection_pool.rb:349:in `block in checkout'
/home/manojava/.rvm/gems/ruby-2.2.0/gems/activerecord-4.2.1/lib/active_record/connection_adapters/abstract/connection_pool.rb:348:in `checkout'
/home/manojava/.rvm/gems/ruby-2.2.0/gems/activerecord-4.2.1/lib/active_record/connection_adapters/abstract/connection_pool.rb:263:in `block in connection'
/home/manojava/.rvm/gems/ruby-2.2.0/gems/activerecord-4.2.1/lib/active_record/connection_adapters/abstract/connection_pool.rb:262:in `connection'
/home/manojava/.rvm/gems/ruby-2.2.0/gems/activerecord-4.2.1/lib/active_record/connection_adapters/abstract/connection_pool.rb:567:in `retrieve_connection'
/home/manojava/.rvm/gems/ruby-2.2.0/gems/activerecord-4.2.1/lib/active_record/connection_handling.rb:113:in `retrieve_connection'
/home/manojava/.rvm/gems/ruby-2.2.0/gems/activerecord-4.2.1/lib/active_record/connection_handling.rb:87:in `connection'
/home/manojava/.rvm/gems/ruby-2.2.0/gems/activerecord-4.2.1/lib/active_record/tasks/postgresql_database_tasks.rb:8:in `connection'
/home/manojava/.rvm/gems/ruby-2.2.0/gems/activerecord-4.2.1/lib/active_record/tasks/postgresql_database_tasks.rb:30:in `drop'
/home/manojava/.rvm/gems/ruby-2.2.0/gems/activerecord-4.2.1/lib/active_record/tasks/postgresql_database_tasks.rb:43:in `purge'
/home/manojava/.rvm/gems/ruby-2.2.0/gems/activerecord-4.2.1/lib/active_record/tasks/database_tasks.rb:163:in `purge'
/home/manojava/.rvm/gems/ruby-2.2.0/gems/activerecord-4.2.1/lib/active_record/railties/databases.rake:353:in `block (3 levels) in <top (required)>'
/home/manojava/.rvm/gems/ruby-2.2.0/gems/activerecord-4.2.1/lib/active_record/railties/databases.rake:359:in `block (3 levels) in <top (required)>'
/home/manojava/.rvm/gems/ruby-2.2.0/gems/activesupport-4.2.1/lib/active_support/dependencies.rb:268:in `load'
/home/manojava/.rvm/gems/ruby-2.2.0/gems/activesupport-4.2.1/lib/active_support/dependencies.rb:268:in `block in load'
/home/manojava/.rvm/gems/ruby-2.2.0/gems/activesupport-4.2.1/lib/active_support/dependencies.rb:240:in `load_dependency'
/home/manojava/.rvm/gems/ruby-2.2.0/gems/activesupport-4.2.1/lib/active_support/dependencies.rb:268:in `load'
-e:1:in `<main>'
PG::ConnectionBad: FATAL:  role "manojava" does not exist
/home/manojava/.rvm/gems/ruby-2.2.0/gems/activerecord-4.2.1/lib/active_record/connection_adapters/postgresql_adapter.rb:651:in `initialize'
/home/manojava/.rvm/gems/ruby-2.2.0/gems/activerecord-4.2.1/lib/active_record/connection_adapters/postgresql_adapter.rb:651:in `new'
/home/manojava/.rvm/gems/ruby-2.2.0/gems/activerecord-4.2.1/lib/active_record/connection_adapters/postgresql_adapter.rb:651:in `connect'
/home/manojava/.rvm/gems/ruby-2.2.0/gems/activerecord-4.2.1/lib/active_record/connection_adapters/postgresql_adapter.rb:242:in `initialize'
/home/manojava/.rvm/gems/ruby-2.2.0/gems/activerecord-4.2.1/lib/active_record/connection_adapters/postgresql_adapter.rb:44:in `new'
/home/manojava/.rvm/gems/ruby-2.2.0/gems/activerecord-4.2.1/lib/active_record/connection_adapters/postgresql_adapter.rb:44:in `postgresql_connection'
/home/manojava/.rvm/gems/ruby-2.2.0/gems/activerecord-4.2.1/lib/active_record/connection_adapters/abstract/connection_pool.rb:438:in `new_connection'
/home/manojava/.rvm/gems/ruby-2.2.0/gems/activerecord-4.2.1/lib/active_record/connection_adapters/abstract/connection_pool.rb:448:in `checkout_new_connection'
/home/manojava/.rvm/gems/ruby-2.2.0/gems/activerecord-4.2.1/lib/active_record/connection_adapters/abstract/connection_pool.rb:422:in `acquire_connection'
/home/manojava/.rvm/gems/ruby-2.2.0/gems/activerecord-4.2.1/lib/active_record/connection_adapters/abstract/connection_pool.rb:349:in `block in checkout'
/home/manojava/.rvm/gems/ruby-2.2.0/gems/activerecord-4.2.1/lib/active_record/connection_adapters/abstract/connection_pool.rb:348:in `checkout'
/home/manojava/.rvm/gems/ruby-2.2.0/gems/activerecord-4.2.1/lib/active_record/connection_adapters/abstract/connection_pool.rb:263:in `block in connection'
/home/manojava/.rvm/gems/ruby-2.2.0/gems/activerecord-4.2.1/lib/active_record/connection_adapters/abstract/connection_pool.rb:262:in `connection'
/home/manojava/.rvm/gems/ruby-2.2.0/gems/activerecord-4.2.1/lib/active_record/connection_adapters/abstract/connection_pool.rb:567:in `retrieve_connection'
/home/manojava/.rvm/gems/ruby-2.2.0/gems/activerecord-4.2.1/lib/active_record/connection_handling.rb:113:in `retrieve_connection'
/home/manojava/.rvm/gems/ruby-2.2.0/gems/activerecord-4.2.1/lib/active_record/connection_handling.rb:87:in `connection'
/home/manojava/.rvm/gems/ruby-2.2.0/gems/activerecord-4.2.1/lib/active_record/tasks/postgresql_database_tasks.rb:8:in `connection'
/home/manojava/.rvm/gems/ruby-2.2.0/gems/activerecord-4.2.1/lib/active_record/tasks/postgresql_database_tasks.rb:30:in `drop'
/home/manojava/.rvm/gems/ruby-2.2.0/gems/activerecord-4.2.1/lib/active_record/tasks/postgresql_database_tasks.rb:43:in `purge'
/home/manojava/.rvm/gems/ruby-2.2.0/gems/activerecord-4.2.1/lib/active_record/tasks/database_tasks.rb:163:in `purge'
/home/manojava/.rvm/gems/ruby-2.2.0/gems/activerecord-4.2.1/lib/active_record/railties/databases.rake:353:in `block (3 levels) in <top (required)>'
/home/manojava/.rvm/gems/ruby-2.2.0/gems/activerecord-4.2.1/lib/active_record/railties/databases.rake:359:in `block (3 levels) in <top (required)>'
/home/manojava/.rvm/gems/ruby-2.2.0/gems/activesupport-4.2.1/lib/active_support/dependencies.rb:268:in `load'
/home/manojava/.rvm/gems/ruby-2.2.0/gems/activesupport-4.2.1/lib/active_support/dependencies.rb:268:in `block in load'
/home/manojava/.rvm/gems/ruby-2.2.0/gems/activesupport-4.2.1/lib/active_support/dependencies.rb:240:in `load_dependency'
/home/manojava/.rvm/gems/ruby-2.2.0/gems/activesupport-4.2.1/lib/active_support/dependencies.rb:268:in `load'
/home/manojava/.rvm/gems/ruby-2.2.0/gems/spring-1.3.3/lib/spring/command_wrapper.rb:40:in `call'
/home/manojava/.rvm/gems/ruby-2.2.0/gems/spring-1.3.3/lib/spring/application.rb:183:in `block in serve'
/home/manojava/.rvm/gems/ruby-2.2.0/gems/spring-1.3.3/lib/spring/application.rb:156:in `fork'
/home/manojava/.rvm/gems/ruby-2.2.0/gems/spring-1.3.3/lib/spring/application.rb:156:in `serve'
/home/manojava/.rvm/gems/ruby-2.2.0/gems/spring-1.3.3/lib/spring/application.rb:131:in `block in run'
/home/manojava/.rvm/gems/ruby-2.2.0/gems/spring-1.3.3/lib/spring/application.rb:125:in `loop'
/home/manojava/.rvm/gems/ruby-2.2.0/gems/spring-1.3.3/lib/spring/application.rb:125:in `run'
/home/manojava/.rvm/gems/ruby-2.2.0/gems/spring-1.3.3/lib/spring/application/boot.rb:18:in `<top (required)>'
-e:1:in `<main>'
Tasks: TOP => db:test:load => db:test:purge
(See full trace by running task with --trace)
```````````````````````````````````

=> Changes made in config/database.yml
`````````````````````````````
# SQLite version 3.x
#   gem install sqlite3
#
#   Ensure the SQLite 3 gem is defined in your Gemfile
#   gem 'sqlite3'
#
default: &default
  adapter: postgresql
  pool: 5
  timeout: 5000

development:
  adapter: sqlite3
  pool: 5
  timeout: 5000
  database: db/development.sqlite3



# Warning: The database defined as "test" will be erased and
# re-generated from your development database when you run "rake".
# Do not set this db to the same as development or production.
test:
  adapter: sqlite3
  pool: 5
  timeout: 5000
  database: db/my_database_test

production:
  <<: *default
  database: db/my_database_product
````````````````````````````````````````

=> ran rake db:migrate.

=> ran
`````````````````````````````
bin/rake test test/models/picture_test.rb
Run options: --seed 102

# Running:

.

Finished in 0.206151s, 4.8508 runs/s, 4.8508 assertions/s.

1 runs, 1 assertions, 0 failures, 0 errors, 0 skips
```````````````````````````

##JSON


=> JSON gem installed using,
``````````````````````````````
$ gem install json
Building native extensions.  This could take a while...
Successfully installed json-1.8.2
Parsing documentation for json-1.8.2
Done installing documentation for json after 1 seconds
1 gem installed
``````````````````````````````

=> How to send JSON+HTTP using ruby 

def "name"

    url = "https://www.example.com:8080/putdataindb"
    uri = URI.parse(url)
    data = {"username"=>USER,                                           #data to send
                  "password"=>PWD}    
   
    headers = {'Content-Type' => "application/json",               #Include headers required for http call
                         'Accept-Encoding'=> "gzip,deflate",
                         'Accept' => "application/json"}

    http = Net::HTTP.new(uri.host,uri.port)   # Creates a http object
    http.use_ssl = true                                          # When using https
    http.verify_mode = OpenSSL::SSL::VERIFY_NONE
    response = http.post(uri.path,data.to_json,headers)
    puts response.code
    puts response.body

end
````````````````````````````````

=> Links reffered
`````````````````````````````````
>http://stackoverflow.com/questions/8517071/send-json-data-via-post-ajax-and-receive-json-response-from-controller-mvc



>http://www.json.org/JSONRequest.html



>http://www.w3schools.com/json/json_http.asp



>http://www.skorks.com/2010/04/serializing-and-deserializing-objects-with-ruby/



>http://stackoverflow.com/questions/4464050/ruby-objects-and-json-serialization-without-rails



>http://flori.github.io/json/doc/



>http://mike.bailey.net.au/2011/02/json-with-ruby-and-rails/



>http://www.tutorialspoint.com/json/json_quick_guide.html



>http://stackoverflow.com/questions/5507512/write-to-json-file-in-correct-format-ruby



>http://stackoverflow.com/questions/28529814/how-to-store-data-from-json-file-into-array-and-hashes



>http://stackoverflow.com/questions/16008978/how-to-set-headercontent-type-application-json-in-ruby



>http://stackoverflow.com/questions/19867354/nameerror-undefined-local-variable-or-method-user-for-mainobject



>https://news.ycombinator.com/item?id=8664671



>http://www.w3schools.com/tags/att_form_enctype.asp
``````````````````````````````````````````


=> Tried by modifying new.html.erb
`````````````````````````````````
<%= form_for(@picture, :html => { :multipart => true , :application/json => true  }) do |f| %>

Error: undefined local variable or method `json' for #<#<Class:0x007ffa48457370>:0x007ffa492f1868>
``````````````````````````````````

````````````````````````````````
<%= form_for(@picture, :html => { :multipart => true , :enctype => application/json  }) do |f| %>


Error: undefined local variable or method `json' for #<#<Class:0x007ffa48457370>:0x007ffa492f1868>
`````````````````````````````````