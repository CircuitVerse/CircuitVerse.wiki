Contributing author: @devartstar


## Setting up without using WSL :
---------------------

On starting the development server using bin/dev you can get this error  :-
-  **Error:**
> ```
> Problems in importing node-modules files in sass files
> ```
> **Solve:**
> If importing CSS in Sass, removing `.css` extension resovlved the error.
> Else for now try commenting the imports.



- **Error:**
> ```
> ERROR: worker mode not supported on ruby on this platform
> ```
> **Solve:**
> `workers ENV.fetch('WEB_CONCURRENCY') { 2 }` comment this in config/puma.rb file



- **Error:**
> ```
> RuntimeError: you are connecting to redis v3.0.504, sidekiq requires redis v4.0.0 or greater
> ```
> Officially Redis is not supported on Windows Machine but in several youtube videos for installing redis in Windows, you will get this [link](https://github.com/microsoftarchive/redis/releases) which will give you the version 3.0.5 as compared to latest version 6.2.6.
> But according to error you need redis version >= 4.0.0
> **Solve:**  
> Try installing [Memurai](https://www.memurai.com/) which is Redis alternative for Windows.





## Setting up using WSL
---------------------------------------------------

**Note:-** Installing Redis.
> Don't just run `sudo apt install redis-serve`r this might get you the older version of Redis
> Follow the instructions on [Official Page](https://redis.io/download)

On running development server
- **Error:**
> ```
> bind: Address already in use
> ```
> **Solve:** 
> Check out this [link](https://stackoverflow.com/questions/32947076/redis-server-in-ubuntu14-04-bind-address-already-in-use)

- **Error:** 
> ```
> IO::EINPROGRESSWaitWritable: Operation now in progress - connect(2) would block
> ```
> **Solve:**  
> Start redis-server manually `redis-server` open another WSL window and run `bin/dev`
