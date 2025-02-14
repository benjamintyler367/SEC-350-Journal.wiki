# Why?

It makes it easy to push my firewall configs to my GitHub and then pull them down later.  

# How?

1. Take a snapshot of your machine before you do this.

2. go into your `/etc/apt/sources.list`

3. add the following lines:

`deb http://deb.debian.org/debian bullseye main contrib non-free`
`deb http://deb.debian.org/debian bullseye-updates main contrib non-free`
`deb http://security.debian.org/debian-security bullseye-security main contrib non-free`

4. run `sudo apt-get update && sudo apt-get install git`

5. see if git is installed by running `git`
