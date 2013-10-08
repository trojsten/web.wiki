Strucny popis toho ako by mal vyzerat vyvoj 1 feature

1. git checkout -b new_feature master  
2. git commit  
3. git pull --rebase master _//chceme mat nase zmeny navrchu mastra_  
4. Pull request  
_Reviewer_  
5. Request changes (Optional)  _//samozrejme autor feature clovek potom aplikuje zmeny a spravi novy pullrequest_   
6. Merge pull request _//Ak uz je vsetko OK_

Pripadne si pozrite toto:  
http://www.atlassian.com/git/workflows#!workflow-centralized

Co nepchat do gitu:
- zakomentovany kod
- nefunkcny kod (do vlastnej branche vprincipe mozte, ale je vhodne to mat v popise ze ten commit nie je funkcny)