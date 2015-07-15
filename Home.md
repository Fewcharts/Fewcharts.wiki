# Processo bug fix per Beppe:

## Sviluppo:
1. `git checkout master`
2. modificare codice
3. test in locale
4. `git commit -a`
5. `git push`
6. test per beta users

## Aggiornare il branch heroku_deploy alle ultime modifiche sul master
7. `git checkout heroku_deploy`
8. `git pull origin master`
9. `git push`

## Rilascio in Produzione:
Dopo aver aggiornato il branch è possibile deployare su heroku col comando:

10. `git push heroku heroku_deploy:master`

# Processo bug fix per collaboratori:
11. `git checkout master`
12. modificare codice
13. `git fetch upstream`
14. `git merge upstream/master`
15. `git commit -a`
16. `git push`
17. mandare pull request su github
18. Beppe, se vuole, fa merge su master e continua dal punto 6