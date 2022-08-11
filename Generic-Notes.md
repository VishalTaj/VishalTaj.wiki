### clear restricted file
```bash
sudo truncate -s0 access.log
```
### puma restart
```bash
RAILS_ENV=production bundle exec puma -C /path/to/puma/file/inside/project/puma.rb --daemon
```
### update wp user password from codebase
```php
echo wp_set_password('your-password', 1);
```
### get the size
```bash
du -hf
```

```bash
df -h
```

### find 5 largest consumed file
```bash
du -a | sort -n -r | head -n 5
```

### check cloud sql proxy

```bash
netstat -tulpn

cat /etc/cloudsql/cloudsql.conf
```

### get the running vms in Virtualbox

```bash
VboxManage list runningvms
```

### remove all prune Resque Workers

```ruby
Resque.workers.first.prune_dead_workers
```

### Postgres reset index
> PG::UniqueViolation: ERROR:  duplicate key value violates unique constraint

```ruby
ActiveRecord::Base.connection.reset_pk_sequence!('moderations')
```