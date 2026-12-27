+++
title = "TIL: How to use multiple arguments in shebang lines"
description = ""
# cover = ""
date = 2024-10-24
draft = false
+++

`env` command allows finding a script's interpreter when its location is a nonstandard one.
In scripts it's recommended to use `env` in [shebang lines](https://en.wikipedia.org/wiki/Shebang_(Unix)) to find the executable and run it.

{{< figure caption="Ruby interpreter is used without any option." >}}

  ```ruby
  #!/usr/bin/env ruby

  puts "Hello, world."
  ```

{{< /figure >}}

On GNU/Linux if it's necessary to run a script's interpreter with options, `env` has to be used with `-S` to pass options in shebang lines.

<!--more-->

{{< figure caption="Ruby interpreter is used with `-I` option to specify $LOAD_PATH directories. " >}}

  ```ruby
  #!/usr/bin/env -S ruby -Ilib:test:.

  puts "Hello, world."
  ```

{{< /figure >}}

`env` could be also used with additional `-v` option.
It's useful for debugging.

{{< figure >}}

  ```ruby
  #!/usr/bin/env -vS ruby -Ilib:test:.

  puts "Hello, world."
  ```

{{< /figure >}}

When executed, the script from above would produce the following output:

{{< figure >}}

  ```console
  #env executing: ruby
  #env    arg[0]= 'ruby'
  #env    arg[1]= '-Ilib:test:.'
  #env    arg[2]= 'bin/test.sh'
  Hello, world.
  ```

{{< /figure >}}
