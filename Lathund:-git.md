# How to Git
1. Uppdatera allt! `git fetch --all` eller `git pull`
1. Skapa en ny branch, med namnkonventionen dinainitialer-namn-på-branch-som-beskriver-saker, som "fh-add-cute-button": `git checkout -b name-of-branch` ex git `checkout -b fh-add-cute-button`
1. Skriv din kod, gör roliga saker.
1. `git pull` för att hämta ner det senaste, och hantera eventuella konflikter 💥 
1. Dags att pusha upp koden! Börja med att addera alla filer du vill pusha: `git add .` (adderar alla filer)
1. Commita det du pushat och skriv ett meddelande om vad du pushar upp: `git commit -m "skriv meddelande här"`
1. Push it! `git push`

Nu kan du i GitHub be om en pull request, så får någon annan titta på vid kod och godkänna den inför en merge 🌻 🌷 

Obs! Om det är första gången du vill pusha något i ny branch, kommer din IDE/Git säga till dig i terminalen. Kör då det föreslagna kommandot. 

## Extra 
**Vet du inte vilken branch du är i?** Lista alla branches med `git branch`. Den branch du är i är stjärnmarkerad.

**Vill du byta branch för allt det du skrev blev fult och dåligt?** Då kan du behöva antingen commita eller stasha. Stasha saker du inte bryr dig: `git stash` sen kan du byta till annan branch och göra rätt. 

**Vet du inte vad du stagat/commitat?** Kolla med `git status`