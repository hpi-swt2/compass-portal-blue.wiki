# Error with node version

The setup doesn't work with node version `v17.2.0`. A working version is `v10.19.0`

# Javascript Packages won't recompile

1. Check node version and maybe switch it
2. Run `yarn install`
3. Run `bundle exec rails webpacker:clobber`
4. Run `rails s`