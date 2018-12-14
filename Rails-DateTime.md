### Date in Timezone
```ruby
Date.current 
# Fri, 14 Dec 2018
Date.current.class 
# Date
Date.current.in_time_zone 
# Fri, 14 Dec 2018 00:00:00 JST +09:00
```
### Cấu hình mặc định múi giờ cho Rails 
file: config/application.rb
```ruby
...
  class Application < Rails::Application
    # set Time zone Janpan +9
    config.time_zone = 'Asia/Tokyo'
  end
...
```
dùng in_time_zone để sử dụng
### Set time zone UTC
```ruby
# Fri, 14 Dec 2018 00:00:00 UTC
Date.current.to_time(:utc)
```