# A New Rails 7 Project in Docker
Here I am at the start of the hackathon for Chime. I want to start tinkering and playing with Rails 7 and Hotwire and get my hands all dirty with grime. Hopefully I will also get a few cuts and bruises along the way and emerge new with some monstrosity under my arm that was my very own creation.

I began by doing what I’ve always done which was to install the latest Ruby via `rbenv` an build a project on my local machine. I don’t think that’s a good plan for long-term though. I want to be able to spin up a new project quickly with Docker and docker-compose so that I can more easily make it portable.

So what does it take to set up a new Docker driven project?

+ Install Docker desktop
+ Make a Dockerfile
+ Build the docker image
+ get it working against the local filesystem so that I can edit freely
- set up rubocop? 
- set up git commit hooks?
- set up some kind of auto test running thing?

Ok well, let’s just start with the first thing

## Install Docker Desktop
I’m not using my work laptop for this because it’s all set up with a lot of things already and I want to run into the obstacles for setting up something new. My personal laptop is an M1 chip and I haven’t set up much on it except for developer tools and git. 

There doesn’t appear to be a way to install docker desktop with home-brew? So I guess I’ll just do the old download way: [Install Docker Desktop on Mac | Docker Documentation](https://docs.docker.com/desktop/install/mac-install/)

Now that it’s downloaded, let’s run it.

[image:F6404376-28CF-4146-94DC-65AB705F8AD8-60614-000006320B488F06/Screen Shot 2022-07-19 at 1.36.20 PM.png]

[image:A3E8B979-24BB-4A57-A4F9-6BFF085F9867-60614-0000063216B444CA/Screen Shot 2022-07-19 at 1.36.37 PM.png]

I’m not going to get into it in much detail. It’s installed. The thing that I haven’t done for a while though and never on Apple Silicon is to allocate resources. Apparently M1 Macs don’t need more that 8gb of RAM… I suppose I’ll be testing that out soon.

We’ll go with these settings for now:

[image:1051F03B-10AA-4A24-AB54-BFCC263606B5-60614-00000633E7113F38/Screen Shot 2022-07-19 at 1.42.50 PM.png]
[image:704E6096-A6D4-4B77-9C89-7940A5EC66F0-60614-00000633E7145F63/Screen Shot 2022-07-19 at 1.42.43 PM.png]
[image:12EC410E-658A-44DB-ABA9-040B1A954E54-60614-00000633E715B399/Screen Shot 2022-07-19 at 1.42.35 PM.png]

Now what? I guess I need to try running something.

## Start With a Dockerfile
This article looks like it’s a promising start to getting going with a new Rails app using Docker.  It looks to be written for Rails 5 so I’m a little nervous about how many changes it will require for 7 but let’s see what happens.

[Quickstart: Compose and Rails | Docker Documentation](https://docs.docker.com/samples/rails/)

Below is what I started with. I modified the original to use Ruby 3.1.2 and removed Node from the install, instead just going with the Postgres client only. 

```
# syntax=docker/dockerfile:1
FROM ruby:3.1.2
RUN apt-get update -qq && apt-get install -y postgresql-client
WORKDIR /myapp
COPY Gemfile /myapp/Gemfile
COPY Gemfile.lock /myapp/Gemfile.lock
RUN bundle install

# Add a script to be executed every time the container starts.
COPY entrypoint.sh /usr/bin/
RUN chmod +x /usr/bin/entrypoint.sh
ENTRYPOINT ["entrypoint.sh"]
EXPOSE 3000

# Configure the main process to run when running the image
CMD ["rails", "server", "-b", "0.0.0.0"]
```

Then I updated the Gemfile to use Rails 7 as a starting point as well. 🤞

```
source 'https://rubygems.org'
gem 'rails', '~>7'
```

Those look like they’re enough changes. The remaining instructions look to be fine, so let’s run them!

Ok we have an error

```
/usr/local/lib/ruby/3.1.0/bundler/rubygems_ext.rb:18:in `source': uninitialized constant Gem::Source (NameError)

      (defined?(@source) && @source) || Gem::Source::Installed.new
                                           ^^^^^^^^
Did you mean?  Gem::SourceList
```

Fortunately this is easy to solve. I just added `gem update --system`  to the Dockerfile so now it looks like this:

```
# syntax=docker/dockerfile:1
FROM ruby:3.1.2
RUN apt-get update -qq && apt-get install -y postgresql-client
RUN gem update --system
WORKDIR /myapp
COPY Gemfile /myapp/Gemfile
COPY Gemfile.lock /myapp/Gemfile.lock
RUN bundle install

# Add a script to be executed every time the container starts.
COPY entrypoint.sh /usr/bin/
RUN chmod +x /usr/bin/entrypoint.sh
ENTRYPOINT ["entrypoint.sh"]
EXPOSE 3000

# Configure the main process to run when running the image
CMD ["rails", "server", "-b", "0.0.0.0"]
```

Strangely the command in the article to run `rails new` is also now blowing up .

```
➜  playful_ruby git:(main) ✗ docker compose run --no-deps web rails new . --force --database=postgresql
Could not find gem 'sprockets-rails' in locally installed gems.
Run `bundle install` to install missing gems.
```

But it looks like I can solve that quickly enough by doing:

```
docker compose run --no-deps web bundle install
```

BUT it still fails. (╯°□°)╯︵ ┻━┻ 


[image:8DED1BE7-2C44-4B28-AB25-332989DEFB3E-60614-00000647BAFCC9C5/hmm-thinking.gif]

After a few minutes of tinkering it seems like there are a few related problems going on here.

Firstly, when I enabled VirtioFS in setting up Docker Desktop I unintentionally made it so that I couldn’t run Postgres. That seemed like maybe the reason that Bundler wasn’t installing the gems. It’s a problem but not _the_ problem. 

Secondly, it seems like I need to set up a bundler-cache volume so that bundler can store the gems on my local system. In order to do that I need to update the docker-compose file. I’ll just share the full path to the bits that were added:

```
services:
  web:
    volumes:
      - bundle-cache:/user/local/bundle
volumes:
  bundle-cache:
```

What this is doing is mapping a volume called `bundle-cache` to a folder inside of the docker container at `/usr/local/bundle`. This is an important hidden detail that we can uncover by peeking into the container’s configuration. 

```
docker compose run --no-deps web env

HOSTNAME=ea2b3d69fa91
RUBY_DOWNLOAD_SHA256=ca10d017f8a1b6d247556622c841fc56b90c03b1803f87198da1e4fd3ec3bf2a
RUBY_VERSION=3.1.2
PWD=/playful_ruby
BUNDLE_APP_CONFIG=/usr/local/bundle
RUBY_MAJOR=3.1
HOME=/root
LANG=C.UTF-8
BUNDLE_SILENCE_ROOT_WARNING=1
GEM_HOME=/usr/local/bundle
TERM=xterm
SHLVL=1
PATH=/usr/local/bundle/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
```

These are the environment variables that were pre-defined on the source Ruby image that we are building off of. We can see that the `BUNDLE_APP_CONFIG` is set. This is defining where we are going to store the working files for bundler. This is important.

## Automate This For Faster Iteration
Since I’ve blown away and re-created my folder a couple of times at this point, it is clear to me that I need to stop doing it manually. I’m going to create a little repository and a script so that I can iterate and learn faster.

[image:084A3419-55F4-43CD-BFC7-52B79442B0CA-60614-0000066BD0C7687C/436C1451-F394-4962-9B25-5C1A25F52DD1.png]

```
➜  rails_docker_starter git:(main) ✗ ls -l
total 40
-rw-r--r--  1 chris  staff   503 19 Jul 16:17 Dockerfile
-rw-r--r--  1 chris  staff    50 19 Jul 15:46 Gemfile
-rw-r--r--  1 chris  staff     0 19 Jul 15:46 Gemfile.lock
-rw-r--r--  1 chris  staff   566 19 Jul 16:59 docker-compose.yml
-rw-r--r--  1 chris  staff   202 19 Jul 14:01 entrypoint.sh
-rwxr-xr-x  1 chris  staff  1061 19 Jul 16:46 new_rails.sh
```

This is what it looks like now. It’s just the files that we were directed to create in the article and a shell script that I can use to put commands into more permanently. I don’t want you to think, dear reader that I just pulled all the shell script commands out of my head. I did [some googling](https://stackoverflow.com/questions/59895/how-can-i-get-the-directory-where-a-bash-script-is-located-from-within-the-scrip) for a [few things](https://linuxhint.com/replace_string_in_file_bash/). But the result is that I can now blow away the folder I’m working on and re-run the script and see what happens. Fast iteration is the key to faster progress.

The end result is something I’m pretty happy with. I now have one command that will run all of the steps in the article and it replaces the ugly `myapp` that they use as the app name with the one I choose to give (in this case `playful_ruby`.) It also starts up the Postgres image, uses `sed` to edit the `config/database.yml` file and creates the database before launching the Rails server.

Since these are all launched now in the background, be mindful of the fact that if you want to shut down the docker containers, change directory into your app folder and run:

```
docker compose down
```
