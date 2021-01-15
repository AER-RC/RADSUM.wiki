For the purposes of this documentation, the assumed RADSUM release version is v2.7.1. The steps for a new release are:

1. Push new code to a branch and submit merge/pull request:

```
git clone --recursive git@github.com:AER-RC/RADSUM.git
cd RADSUM
git branch v2.7.1
git checkout v2.7.1
... (copy over modified files)
git commit -a -m 'code changes for RADSUM v2.7.1'
git push origin v2.7.1
```

Merging and pulling should be done in the [web interface](https://github.com/AER-RC/RADSUM/branches).

Alternatively, commit and push new code to master branch:

```
git clone --recursive git@github.com:AER-RC/RADSUM.git
cd RADSUM
... (copy over modified files)
git commit -a -m 'code changes for RADSUM v2.7.1'
git push origin master
```

2. Draft a [new release](https://github.com/AER-RC/RADSUM/releases). Tag and Release Title should be `v2.7.1`, and Target should be `master`. What's New bullets should be added in description.

3. Update Wiki pages (certainly [What's New](https://github.com/AER-RC/RADSUM/wiki/What's-New), possibly others like [References and Publications](https://github.com/AER-RC/RADSUM/wiki/References-and-Publications))

4. update `README.md` files ([Cloning the Latest Release](https://github.com/AER-RC/RADSUM#cloning-the-latest-release-) section and anything else that might refer to previous release)

5. Download Release/Tag into `/nas/project/rc_static/models/aer_RADSUM` or model of interest

```
mkdir RADSUM_v2.7.1
cd RADSUM_v2.7.1
wget --output-document RADSUM_v2.7.1.tar.gz https://github.com/AER-RC/RADSUM/archive/v2.7.1.tar.gz
tar xvf RADSUM_v2.7.1.tar.gz
mv RADSUM-2.7.1/ RADSUM
```

6. Local version update

This procedure is identical to the one for [LBLRTM](https://github.com/AER-RC/LBLRTM/wiki/LBLRTM-New-Release-Procedure).
