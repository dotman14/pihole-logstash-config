# pihole-logstash-config

This is a work in progress, but should work for most pihole log formats.
Make sure to update the filter criteria `if [event][original] =~ /pihole/` to what makes sense in your environment, and also the `output`.
