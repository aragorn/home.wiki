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

 * 