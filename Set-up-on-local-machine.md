Follow the guide here to get your local development site running: https://docs.github.com/en/pages/setting-up-a-github-pages-site-with-jekyll/testing-your-github-pages-site-locally-with-jekyll

Make sure your terminal window is in the root of the repository.

This will take you through the following steps:

1. Install development packages 
1. Install bundler: `gem install bundler`
2. Install Jekyll dependencies: `bundle install`
3. Start the development server: `bundle exec jekyll serve`

# Useful information

* When modifying any file in the scripts folder you will also need to ensure the file has the correct permissions in git. This is done with the command `git update-index --chmod=+x script/<file name>`