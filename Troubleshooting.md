- **gem install fails with...**
  ```
gem install chef-provisioning-oneview
Building native extensions.  This could take a while...
ERROR:  Error installing chef-provisioning-oneview:
    ERROR: Failed to build gem native extension.

    /usr/bin/ruby extconf.rb
creating Makefile
/usr/local/share/gems/gems/libyajl2-1.2.0/ext/libyajl2
extconf.rb:104:in `makemakefiles': unhanded exception
    from extconf.rb:138:in `<main>'
  ```
   - **Solution:** Ensure that both make and gcc packages are installed, then try again.