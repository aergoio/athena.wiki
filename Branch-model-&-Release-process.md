# Branch modal & Release process

## Branch model

### Develop/xxx

We have several sub projects as a monorepo. Each project has little in common. So we use develop branch for each sub-project.  
For example, if we are developing athena-analysis, main branch would be `develop/athena-analysis`. Each tag is made in each develop branch.

### Master

Master branch holds all the released one.

## Release process

Simple release process.

1. Make sure all tests passes
2. Make a tag named `athena-xxx@vx.x.x`
3. Merge it to master
4. Remove develop/athena-xxx branch
5. Make develop/athena-xx branch from master