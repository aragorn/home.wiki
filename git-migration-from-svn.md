* http://blogs.atlassian.com/2012/01/moving-confluence-from-subversion-to-git/
* https://www.atlassian.com/git/tutorials/migrating-convert

* example
 * java -jar ~/svn-migration-scripts.jar create-disk-image 15 GitMigration
 * prepare authors.txt
 * git svn clone --trunk=/dha_dic/trunk --branches=/dha_dic/branches --authors-file=authors.txt --username=ssdbuilder http://source.daumcorp.com/private/dha dha_dic
 * git push -u origin --all

    _ ! [rejected]        master -> master (non-fast-forward)
    error: failed to push some refs to 'https://github.com/aragorn/dha_dic'
    hint: Updates were rejected because the tip of your current branch is behind
    hint: its remote counterpart. Integrate the remote changes (e.g.
    hint: 'git pull ...') before pushing again.
    hint: See the 'Note about fast-forwards' in 'git push --help' for details.

 * git pull origin master
 * git push -u origin --all
 * 
Counting objects: 16181, done.
Delta compression using up to 8 threads.
Compressing objects: 100% (2421/2421), done.
Writing objects: 100% (16180/16180), 216.46 MiB | 2.84 MiB/s, done.
Total 16180 (delta 13472), reused 15951 (delta 13269)
