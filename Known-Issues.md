# Error with node version

The setup doesn't work with node version `v17.2.0`. A working version is `v10.19.0`

# Javascript Packages won't recompile

1. Check node version and maybe switch it (e.g. `nvm use v16.13.1`)
2. Run `yarn install`
3. Run `bundle exec rails webpacker:clobber`
4. Run `rails s`

Maybe step 2 is not necessary but this works fine for me.