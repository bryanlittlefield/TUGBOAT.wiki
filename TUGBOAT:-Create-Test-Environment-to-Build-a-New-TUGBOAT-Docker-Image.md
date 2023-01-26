# Running the script below will fully set up an Environment to Update the Docker Images. 
> This is intended to be used for contributing to the project. NOT used to Develop with TUGBOAT. 

**Actions:**

1. Pull Git Branches
1. Rename Docker Files
1. Building Test TUGBOAT File Structure
1. Removing Unused Directories/Files
1. Update `docker-compose.yml` file to use Dockerfiles
1. Runs `docker-compose up -d`


***


**Run Command:**

```
curl -O https://gist.githubusercontent.com/bryanlittlefield/8a2ba8fa4c9ae84cc370c8cea5074a7a/raw/build-tugboat-update-env.sh && sh build-tugboat-update-env.sh
```

