* http://blogs.atlassian.com/2012/01/moving-confluence-from-subversion-to-git/
* https://www.atlassian.com/git/tutorials/migrating-convert

* example
 * java -jar ~/svn-migration-scripts.jar create-disk-image 15 GitMigration
 * prepare authors.txt
 * git svn clone --trunk=/dha_dic/trunk --branches=/dha_dic/branches --authors-file=authors.txt --username=ssdbuilder http://source.daumcorp.com/private/dha dha_dic
