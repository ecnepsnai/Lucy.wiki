After a year of inactivity I've decided to officially abandon Lucy.  I've pushed one last commit that should hopefully fix a few killer bugs.

# I strongly advise against the use of Lucy in production!

Lucy is **NOT SECURE** and its use in production would not be wise.  Lucy uses lightly salted MD5 hashes for its password which are not considered secure at all.  As well, very little to none pentesting has been done on Lucy.