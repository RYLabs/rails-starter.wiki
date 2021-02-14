# Overview

Application configuration utilizes the Anyway Config gem, which gives us great flexibility in how we can configure our application.

### References

* [Anyway Config Project on Github](https://github.com/palkan/anyway_config)
* [Anyway Config: Keep your Ruby configuration sane](https://evilmartians.com/chronicles/anyway-config-keep-your-ruby-configuration-sane)

# Credentials File

## Multi-Environment Credentials

Rails 6 adds support for environment specific credentials file, giving us the ability to define environment specific credentials without having to share the master key:

```/bin/bsh
rails credentials:edit --environment production
```

### References
* [Rails 6 adds support for multi environment credentials](https://blog.saeloun.com/2019/10/10/rails-6-adds-support-for-multi-environment-credentials.html)