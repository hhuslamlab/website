# Website

This is the source code for the https://slam.phil.hhu.de/ website.

## Installation

### Linux (ubuntu-based distros) and WSL

Install Hugo **extended** 0.74.3 and Golang. The extended build is required: the
standard build cannot compile the theme's SCSS and the build fails with a `TOCSS` error.

``` sh

wget https://github.com/gohugoio/hugo/releases/download/v0.74.3/hugo_extended_0.74.3_Linux-64bit.deb
sudo dpkg -i hugo_extended_0.74.3_Linux-64bit.deb
sudo apt install golang

```
#### Run hugo server

Check if Hugo is installed (the output should show `v0.74.3` and `/extended`)

```sh
hugo version 
```

### MacOS

Install brew 

``` sh
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"

```

Install Hugo and Golang


```
brew install hugo
brew install golang
```

## Building

``` sh

hugo

```

## Running

``` sh

hugo server

```
## Contributors
[**Akhilesh Kakolu Ramarao**](https://slam.phil.hhu.de/authors/akhilesh/)

[**Anna Stein**](https://slam.phil.hhu.de/authors/anna/)

[**Nele Mastracchio**](https://slam.phil.hhu.de/authors/nele/)

[**Hanxin Xia**](https://slam.phil.hhu.de/authors/hanxin/)

[**Dalia Carvalho Rodrigues**](https://slam.phil.hhu.de/authors/dalia/)

## License

[MIT LICENSE](https://github.com/hhuslamlab/website/blob/master/LICENSE.md)
