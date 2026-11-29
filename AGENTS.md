# Jekyll Pages build

In `.github/workflows/jekyll.yml`, keep `jobs.build.runs-on` pinned to `ubuntu-24.04`, not `ubuntu-latest`. The rolling label moved to Ubuntu 26.04 before the pinned `ruby/setup-ruby` action recognized it.

When upgrading the runner, check that the exact `ruby/setup-ruby` revision supports the proposed image and provides the workflow's Ruby version on it. Keep the new image label explicit and verify a Jekyll build on that image. This rule applies to the build job; the deploy job does not install Ruby.
