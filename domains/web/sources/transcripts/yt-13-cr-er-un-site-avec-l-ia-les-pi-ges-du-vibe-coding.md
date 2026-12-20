# Créer un site avec l’IA : les pièges du vibe coding

- **YouTube URL**: https://www.youtube.com/watch?v=avSfv37o3ik
- **Chaîne**: Artisan du Numérique
- **Durée**: 2204s | **Date**: 20261011 | **Langue sous-titres**: fr

## Description de la vidéo

Créer un site web avec l’IA semble devenu facile. Mais un site généré en quelques minutes est-il vraiment fiable ? Dans cette vidéo, je parle de vibe coding, des pièges d’une publication trop rapide et du travail nécessaire pour construire un site fonctionnel, maintenable et adapté à ses utilisateurs.

Retrouve mes contenus et mes services sur mon site :
https://artisan-du-numérique.fr 

 Une chose reste essentielle : comprendre ce que l’on construit et vérifier que cela fonctionne au-delà de la page d’accueil.

Au programme :

• L’évolution des outils de création de sites web et de leurs coûts : abonnement et site terminé, ce n’est pas le même budget.
• La différence entre un site publié après un seul prompt et un projet développé à travers de vraies sessions de travail avec l’IA.
• L’importance d’une arborescence claire : dossiers, fichiers CSS, JavaScript et images, plutôt qu’un fichier de 38 000 lignes.
• Le fonctionnement d’un site : front-office, back-office, PHP, base de données et hébergement.
• Les vérifications indispensables : formulaires, navigation, affichage mobile, accessibilité, performances, sécurité et confidentialité.
• Pourquoi savoir mettre son site en ligne avec un outil comme FileZilla permet de rester autonome lorsque l’assistant IA atteint ses limites de tokens.

L’IA peut être une aide précieuse pour développer. Encore faut-il définir les besoins, structurer le code, tester, corriger et préparer la maintenance. Multiplier les prompts ne suffit pas : 

---

## Sous-titres / Transcription intégrale nettoyée

Bienvenue, tu as rien compris. Il y a 9 mois j'emballais des Kinder Bueno à Ferrero. À la base des bases des projets sont nés à base de jus de cerveau, pas de jus de merde. C'est simple, tu as plus de token, tu es [&nbsp;__&nbsp;] On va parler de site web. On va parler d'IA, on va parler de site web, on va parler de de vibe coding. [musique] [grognement] Bonjour ou bonsoir en fonction de

l'heure par laquelle tu regardes cet Artisan du Numérique. Bienvenue sur cette chaîne YouTube. Aujourd'hui, on va faire une petite vidéo qui était pas spécialement prévue au programme. Euh, mais qui me tient quand même à cœur parce que [grognement] hier soir je suis tombé sur un truc sur YouTube. Je suis je suis tombé sur un un créateur de contenu qui qui semblait faire étonnamment le

genre de choses que je je m'étais donné pour objectif de faire. Et je voulais du coup regarder à titre de curiosité. Et je me suis dit non, tu non, tu faut pas faut pas faire quand des trucs comme ça. Parce que là le le le problème c'est qu'on arrive à un moment, on va parler de site web. On va parler d'IA, on va parler de site web, on va parler de de vibe coding. Et

au-delà d'être un sujet à la mode, euh ça doit quand même être un sujet qui doit être pris au sérieux euh parce que c'est là c'est inadmissible. C'est-à-dire que quand on écoute des gens euh nous dire que ouais non ben en gros tu prends tu prends tu prends Cloud euh [grognement] Cloud Cloud euh tu tu lui dis ouais fais-moi un site internet et euh et bam et après tu lui dis ben

ajoute-moi un bouton et bam et après tu dis ben tu me mets ça sur mon hébergeur et bam et c'est super simple de devenir entrepreneur du coup et et l'IA va tous nous nous buter et non. On est loin du réel, mais à des années lumières. Sincèrement. Euh, déjà, on fait pas un site web en un prompte avec l'IA. Faut qu'on se le dise. Ça demande du travail. ? Ça demande de la vérification

étape par étape. Ça demande de l'orchestration et de l'organisation et de la structuration aussi. Parce qu'il y a des des des façons de travailler. Il y a des il y a des normes. Et en fait, l'IA, le problème, c'est qu'elle te pond un truc euh qui visuellement, tu vas te dire euh "Bah, ça marche. C'est bien. C'est cool." Mais euh quand tu passes au-delà du visuel, hein, que tu regardes vraiment

derrière l'écran, à savoir dans les lignes de code, je suis pas codeur, je suis pas développeur, je suis rien de tout ça, j'ai jamais écrit une seule ligne de code de ma life, je serais même pas en lire une. Euh, par contre, j'ai un cerveau. Donc, ça veut dire que même à titre de curiosité, quand l'IA va me pondre un un un fichier codé, je vais avoir le recul nécessaire pour

juste double double-cliquer dessus et l'ouvrir avec VS Code, histoire de me faire une idée de ce à quoi ça peut ça peut ressembler. Bon, euh, très tôt, je me suis heurté à un problème de structuration en faisant confiance à l'IA. Et je pense que ce problème, c'est un problème que beaucoup de gens rencontrent, mais ne s'en mais qui ne s'en aperçoivent pas. Parce que quand tu

as un main.js de 38000 lignes qui est un parchemin romain qui se déplie sur plusieurs générations, pour retravailler ton code, mon pote, c'est une galère. Alors, même si tu veux pas le retravailler toi, quand tu le fais retravailler par l'IA, le nombre de tokens que ça te bouffe juste pour que l'IA puisse changer ta couleur orange en couleur violette, juste parce qu'elle est au milieu de ton

code et qu'elle a dû se taper 18000 lignes avant. ? Euh, quand on fait un site web ou quoi, on orchestre les trucs par dossier. Il y a une arborescence de dossier. Je vous je vous ai fait une petite illustration avec chat GPT parce que je manque d'originalité et du coup euh et j'avais la flemme de de faire chauffer la carte graphique à utiliser des modèles en

local sur config vie pour avoir à peu près un ce genre de visuel alors que j'avoue que avec GPT c'est quand même vraiment beaucoup plus simple c'est tu mets ton cerveau dans un tiroir, tu dis "Ben moi je veux une illustration qui montre qu'en fait ben il y a des connards qui vendent des formations et qui codent des trucs mais qu'en fait c'est des parchemins romains."

Je vise personne. Euh non non ouais du coup euh je manque d'originalité donc j'ai fait des petites illustrations vite fait avec chat GPT parce qu'en fait ça m'a gonflé. Ça ça ça m'a gonflé. J'en ai débattu enfin on en a parlé hier avec Hypothèse. Euh c'est c'est un bordel. C'est un bordel. Bref en gros juste sur cette illustration tout simplement. Ça ça s'appelle

structurer. On va la faire simple pour les cerveaux simples avec des choses basiques. ? Structurer c'est ? C'est avoir des dossiers, des sous-dossiers et des fichiers qui sont rangés dans les dossiers à quoi ils correspondent. Qu'est-ce qu'il y a besoin que je répète ? Tu ranges tes JS dans un dossier JS, tes CSS dans un dossier CSS, tes IMG dans un dossier IMG, ton index, ton back-office et

cetera. Bref, tu structures les choses. Ce qui fait que normalement quand tu cliques sur euh ben là par exemple ta navigation GSE JS pardon .js tu as pas plus qu'une quinzaine de lignes de code. C'est pas lourd. Ça se permute facilement. L'IA peut travailler avec sans te bousiller euh toute ta ta consommation de token juste pour te changer euh une petite erreur ou un petit bug en ligne

6. ? Il est pas obligé de se taper euh ! Ben j'avais ça à rectifier et du coup il a fallu que je me retape tout ça avant. Donc en fait tu as plus de token. Voilà. Le problème il il vient à la base de ça. Donc quoi qu'il arrive petit tips, petit conseil, si vous voulez faire un petit site, même une application, n'importe quoi à la base des bases, demandez à votre

modèle, peu importe lequel, moi personnellement c'est Claude euh je demande à Claude de me structurer et de m'organiser le code de l'application que je lui demande de faire avec une arborescence et une orchestration simplifiée. Tu me ranges les CSS avec les CSS, les JS avec les JS. Et tu me fais ça pour tout. Pas juste un [&nbsp;__&nbsp;] de fichier de 38000 lignes

comme on peut voir à Gisti juste ici en HTML où il y a rien qui fonctionne. Parce que c'est pareil. Comment ça fonctionne vraiment un site ? Ça marche ? Ben ça marche comme ça. En gros vous avez un front office. Donc euh la page publique sur lesquelles vos clients vont aller sur votre site et cetera. Alors, ça doit être beau, ça doit être sympa, ça doit être fluide, ça doit

charger sans problème de de de de visuel ou ou quoi que ce soit, mais surtout ça doit être cohérent. La cohérence, j'ai j'insiste vraiment sur ce sur ce terme, la cohérence et les boutons qui fonctionnent. ? Parce que des fois l'IA elle te dessine des boutons et tu tu tu cliques et ça clique pas. Tu ? Pourquoi ça clique ? Ah ben je pensais pas que tu voulais cliquer.

! C'est ça l'IA, c'est loin de tuer des gens. On est le pas du tout sur un truc un délire à la Skynet ou je sais pas quoi, contrairement à ce qu'on voudrait nous croire. Et ceux qui me disent en commentaire qu'on n'est pas loin de l'AGI et cetera, euh mes couilles, parce que quand l'AGI euh elle te fait ça mon pote, bon, bah si demain tu donnais à l'IA les clés euh du gouvernement ou de décisions

d'infrastructure ou de tout ce que tu veux, euh le probable résultat qui est à la clé, c'est un truc en mode ouais t'inquiète, vas-y c'est bon, ça marche. Et tout est si tu plantes. Parce que du coup, on récap vraiment sur comment ça marche. Tu as ton front page qui est juste ici, derrière quoi tu dois avoir obligatoirement un back office en tant que que que gérant. Donc ça veut

dire que quand tu vas devoir mettre des produits en ligne, tu le mettras sur ton back office qui va lui se charger de les mettre en ligne, ce qui te permettra d'avoir un gestionnaire de stock, ce qui te permettra d'avoir une base de données avec euh les images de tes euh de tes produits, si jamais tu veux changer de photo pour ton pour ton produit. Euh si jamais tu veux changer

la description, ajouter une ligne et cetera toi-même. Si tu jamais tu veux évoluer le enfin modifier le prix ou quoi que ce soit, ajouter un autre onglet ou une autre page, bref, absolument tout doit se faire dans ton back office. Ceux qui pondent des sites web en mode euh yolo yolo, je balance ça sur un hébergement et comment je fais ? Salut chat, tu peux me mettre mon site en ?

Bien sûr, pas de problème. Voilà, il est en ligne. Ah bah ! Donc quand tu as plus de token, tu peux pas modifier ton site, tu peux pas ajouter un produit, tu peux pas faire des mises à jour, tu peux même pas remettre en ligne une nouvelle version. C'est ! On va se retrouver avec un amas de merde sur le web. Donc on reprend les bases encore une fois, front page, back

office. Pour que ces deux-là fonctionnent ensemble, ça se gère avec le PHP qui lui est en gros euh quand un client il va cliquer sur lire l'article, lui il va sélectionner l'article qui que qui doit afficher ensuite sur ta frontpage et il va te l'afficher. Il va ensuite te prendre en compte euh le clic qui a été effectué et cetera et cetera et cetera. Il va pouvoir gérer euh si tu as envie

de mettre des promotions à telle heure et cetera de façon automatique. Bref, le PHP, c'est ce qui c'est ce qui donne vie tout simplement à ton site et c'est ce qui permet de de faire gérer enfin de permuter les infos de ton backoffice vers ton ton ta frontpage. Parce que si tu as juste une frontpage et un backoffice, c'est top. Mais la jonction entre les deux, elle

est pas prête d'être effectuée. Et le PHP, c'est un boulot. ? Au-delà de ça, il te faut quand même une base de données sur laquelle tout est référencé, tout est stocké. Donc par exemple, euh tes petits qui tes fichiers, tes machins, tes trucs, d'abord ils sont dans ta base de données pour qu'ensuite ton PHP puisse les traiter, puisse traiter les infos que tu as

mettre dans ton backoffice pour qu'ils apparaissent ensuite sur ton site public. Je vous la fais vraiment vulgairement, mais déjà c'est un petit peu mieux expliqué que ce que je vois sur sur YouTube. Donc très La phrase, elle est nickel. Vous publiez, le PHP il traite, la base conserve, le site affiche. Normalement, juste ici avec ça, il y a quand même deux trois notions que vous réussissez à

capter pour pas faire euh enfin pas pour pas contribuer à l'espèce de déchetterie publique qu'on va avoir en ligne avec des des sites qui sont pas fonctionnels, qui qui où c'est un bordel, mais laisse tomber pour reprendre quelque chose. Parce que encore une fois, si tu veux te démerder par toi-même, que tu as plus d'abonnement Cloud, que tu as plus d'abonnement de chat GPT parce que les

temps sont durs ou parce que je sais pas, il y a un problème entre tiers fable 5 à tout hasard. Bah ouais, tu fais ton site. C'est Cloud qui l'héberge, oh oh tout seul, yolo yolo. Euh puis à un moment donné, on te dit "Bah mais non, mais tu comprends bah le gouvernement américain, il essaie de dire que bon en fait Claude, il est réservé que aux ressortissants enfin que

aux aux aux américains." Comme ça a été le cas pour Fab. Donc Donc toi tu vas sur Claude, tu es en panne. Tu as pas le passeport qu'il faut. ! Mais [grognement] je fais comment pour mon ? C'est toi qui gérait tout et tout. Moi là, je suis à poil du coup. Je peux pas ajouter un produit, je peux pas faire une mise à jour, je peux même pas le fermer, je connais même pas ma

clé d'accès. De mon hébergement. Parce que tu as vu euh C'est Claude qui gère. Non. On fait pas ça. On fait pas. L'IA peut t'aider à faire des choses, à réaliser des projets, à concrétiser et à aboutir des projets sur lesquels tu n'aurais pas spécialement les compétences ou les outils ou la compréhension même des outils qu'il faut pour obtenir le résultat que tu pouvais

souhaiter. Mais en aucun cas c'est l'IA qui gère ce projet. Une fois qu'il est fonctionnel. En aucun cas. Tu peux automatiser des choses, tu peux te servir de l'IA pour crafter des des des logiciels et cetera euh pour t'aider à faire tes mises à jour et cetera, mais tu dois quand même avoir un œil, une main mise euh sur comment ça fonctionne déjà à minima pour

pas être largué en mode "Bah oui, je vends un produit, je vends des formations." Super, tu vends des formations, tu es même pas foutu de savoir ce que c'est qu'une [&nbsp;__&nbsp;] de base SQL. Non parce que le le CMS c'est pas euh juste un front page et machin. Non, CMS, c'est à ton front page, c'est à ton back office, c'est à ton PHP qui relie les deux, c'est l'entièreté des choses les

CMS. Donc quand il y a un connard qui dit sur le web que entre guillemets euh bah tu as ton front page et puis après bah il te faut juste une intégration style CMS Ouais, non mais c'est super. C'est à la base des bases des projets sont nés à base de jus de cerveau, pas de jus de merde. Donc si c'est pour compresser ta merde et en faire de la disti- de la de la distillerie, la mettre sous champomi,

tac, en bouteille, mais ça c'est une bonne cuvée de pisse ça. Bref, je m'égare. Le sujet étant que euh mais c'est c'est enfin faut faut vraiment prendre ça en compte. Puis même légalement, c'est quand euh c'est Claude ou ou ton agent ou je sais pas quoi qui euh gère tes mises en ligne de tes articles ou quoi et que tu as même pas vérifié ce dont il parlait, comment c'était lu,

orchestré et comment ça a été mis en ligne, tu tu mais tu mais c'est de la merde en barre. Tu réponds pas au RGPD, tu réponds pas au à l'IA Act, tu réponds pas au au au au strict modèle de savoir ce que tu publies sur le net. Parce que si c'est ton business, ça c'est quand même important. Tu de de savoir ce que tu vends dans tes propres formations. Enfin je sais enfin moi

c'est un monde qui me qui me dépasse. Donc autant l'IA c'est super pour faire plein de trucs, mais euh les humains, faut va falloir relever le niveau parce que là ça devient un enfer, sincèrement. Donc l'illustration elle est simple, tu as plus de tokens, tu es [&nbsp;__&nbsp;] Tu as plus de tokens, ton abonnement il est épuisé, tu es [&nbsp;__&nbsp;] Pas plus simple. Tandis que si vraiment

tu te sers de l'IA pour t'aider à réaliser des choses et t'apprendre à comment euh te te sentir indépendant de tout ça, dans ce cas-là, tu peux lui demander même de t'apprendre comment fonctionne euh une une mise en ligne d'une mise à jour de ton site. Ben en fait, il faut que tu reprennes tes tes tes dossiers en local euh qui ont été récemment mis en ligne parce que

tu ne fais jamais enfin tu ne mets jamais euh une mise à jour de ton site en ligne avant même de l'avoir testé sur ton serveur en local. C'est enfin tu le fais une fois, mais pas deux. Parce que quand tout plante après, c'est c'est super. C'est nickel quoi. Tu t'en sors mais comme un chef. Donc, l'idée, c'est vraiment de Moi par exemple, je suis hébergé sur OVH,

j'utilise FileZilla avec mes clés d'accès, mes mots de passe et cetera, pour me connecter et là ensuite après, je viens transférer les euh dossiers ou les fichiers que j'ai modifiés concernant la mise à jour que je souhaite appliquer et uniquement ces dossiers-là et je les téléverse à l'endroit où ils doivent où ils doivent être téléversés. Ça prend 5 minutes à faire.

Mais au moins j'ai le sentiment de maîtriser mon sujet, quoi. Donc euh sincèrement, c'est ultra important. C'est C'est des Ça beau être des notions euh qui ont l'air complexes et cetera, ça ne ça ne l'est pas. Il y a 9 mois, euh j'emballais des Kinder Bueno à Ferrero. ? Aujourd'hui, c'est la donne elle a changé parce que j'ai appris énormément de choses. Appris. J'ai appris. J'ai passé

du temps à apprendre des choses. Bien sûr, l'IA ça facilite le travail, ça peut te permettre de concrétiser énormément de trucs. Tu veux coder une application, paf, tu peux coder une application. Tu veux coder euh un site internet, tu peux coder un site internet. Tu veux coder un jeu vidéo, tu peux coder un jeu vidéo. Et parfois même tu fais les trois dans la même journée.

C'est pas le problème. Maintenant, ce qu'il faut, c'est de la créativité, un esprit de synthèse, travailler sur comment orchestrer les choses, histoire d'avoir une idée claire de la situation et de la demande, du contexte, apporter un maximum de contexte à ton IA pour pouvoir que enfin de pour faire en sorte que ton projet il soit vraiment abouti et qui corresponde à tes attentes et pas

seulement "Oh [&nbsp;__&nbsp;] ça !" Oui, bah si tu es surpris que ça marche, est-ce que c'est ton seul critère de ? Bienvenue, tu as rien compris. Mais rien du tout. Et je suis désolé hein, je prends un ton un petit peu euh un petit peu vénère, je le suis pas, mais euh mais non, j'avoue, c'est que enfin je je me demande comment ça va se passer dans les dans les mois et les années

futures. Parce que j'ai l'impression que la légitimité s'est perdue. Euh que les gens euh pré se prétendent des bosses des bosses des bosses jusqu'au point de vouloir vendre même des formations sur comment on sert de l'IA. Euh je dis pas le contraire, j'en ferai peut-être un jour. Mais avant ça, je veux être sûr de maîtriser à 100 % mon sujet. C'est tout simple. Et quand je publie

une vidéo, j'en publie pas tous les jours parce que je veux être sûr que la vidéo elle est exploitable, qu'elle est potable, que euh c'est pas la course à la publication et euh au référencement ou quoi que ce soit. J'aime bien être vu. J'aime bien avoir des vues. Euh c'est cool d'être référencé. Mais ce que je veux avant tout, c'est fournir du travail enfin, produire du fournir du

travail qui a été produit avec le plus sérieux et avec un minimum de fiabilité. Du moins qui qui correspond au seuil des standards normaux, quoi. Parce que euh Non mais les sites en mode "Vas-y, t'inquiète, je te fais ci, je te fais ça." D'accord. Et c'est pas parce que euh Claude est nul ou l'IA est nulle ou enfin, je dis Claude mais ça peut être chat ou Mistral ou Dipsyk ou des modèles

en IA en local, même si j'avoue que aujourd'hui coder un site, enfin, vibe coder un site avec de l'IA en local, ça prend énormément de temps et de ressources et il faut c'est un autre domaine. Donc, je comprends l'engouement vers le cloud et tout. Moi, je l'ai fait. Euh j'en suis vraiment très satisfait bah parce que enfin là, c'est super simple. J'ai besoin de quatre

illustrations à tout péter. Je demande à chat GPT, c'est nickel. Euh j'ai besoin de vibe coder un petit truc de merde en HTML, euh je demande à Claude, c'est nickel. Mais par contre, si je veux pousser un truc vraiment, c'est pas il s'agit pas de demander seulement à Claude ou à chat GPT de le faire mais penser le truc déjà tester les fonctionnalités que tu apportes à ton

application à ton logiciel ou quoi que ce soit pour être sûr que ça marche parce que si c'est un produit que tu veux vendre derrière tu te dois d'être fiable à 100 % parce que les gens même une formation c'est c'est je vois des gars qui vendent des formations à 1500 boules mais tu ils regardent même pas leur propre site internet et ils te disent dans la formation

comment gérer ton site web à toi on est ? C'est quoi le ? Enfin je donc bref euh on se la fait ou ? On se la fait ou ? Je sais il y a beaucoup de mots mais c'est pour reprendre aussi tout ce qu'on vient de dire et [grognement] savoir d'où on part parce qu'avant un site web WordPress et cetera c'était plus ou moins ça [grognement] et on en revient principalement aux

mêmes valeurs c'est que pour faire ça et ça fonctionne avec des des des données qui enfin des des process de fonctionnement qui aujourd'hui restent les mêmes il y a pas de secret euh le côté vas-y je te bidouille un truc super rapide mais ça marche on s'en va à la catastrophe sur le net la catastrophe et j'avoue que doit y avoir des développeurs ou des web designers ou quoi qui doivent saigner

des yeux mais laisse tomber quoi en voyant l'émergence de de tout ce genre de trucs c'est c'est n'importe quoi et je prétends pas encore une fois être webmaster designer codeur euh non non je suis juste un mec qui utilise Claude avec un abonnement à 20 balles et qui a envie de faire des trucs et d'apprendre des trucs. Euh, ça va pas plus loin que ça. Mais je me rends compte que tu as vu,

c'est facile. Enfin, c'est facile. Tu peux arriver à des résultats vraiment de bons résultats avec l'IA mais avec du travail. Avec de un apprentissage au minimum de 30 % de la somme des choses que tu es en que tu es en mesure de traiter. Si tu connais 30 % du domaine que tu veux traiter avec l'IA normalement tu as pas trop de difficultés. Si tu connais 2 % du sujet

tu vas te faire mais plumer parce que ça va te sembler super mais il y a qu'à toi que ça semblera super. Et à ceux qui ne connaissent pas, bien évidemment. Et après, pourquoi est-ce que c'est c'est si ? Pourquoi c'est si grave de faire de la merde sur internet et de publier de la bidouiller sur ? Pourquoi c'est si ? Euh, parce que si tu en fais ton métier et si tu veux vendre des choses, déjà tu

pars avec un le désavantage structurel d'être inabouti, d'être inachevé de proposer des des choses rapides, marketing mais qui ne sont pas spécialement à la hauteur de de ce qu'elles devraient être. en temps normal. Dans un second temps euh tu peux pas construire une carrière ou une présence sur le web avec pour seul objectif de publier de la merde mais d'en publier, quoi.

Maintenant, l'intérêt c'est de enfin, si l'idée c'est d'être pédagogue avec les gens et de même de faire comprendre ou euh ou de donner envie aux gens de de vouloir faire leur propre projet euh accompagner avec l'IA, tu te dois, si c'est telle est ta volonté, de de de vouloir transmettre un minimum de de de savoir-faire ou d'idées ou de façon de procéder, c'est de pas dire de la merde, quoi.

Juste pour être le premier à avoir dit de la merde. Enfin, c'est moi, c'est une course que je comprends pas. J'avoue que je publie pas énormément, je prends énormément de temps pour pour faire des vidéos, mais parce que euh je enfin je je j'en fais entre-temps. Mais je les publie pas parce que euh j'estime qu'elles ne sont pas à la hauteur ou parce que le sujet a été

grillé euh ou parce que ça a pas spécialement sa place sur ma chaîne parce que j'ai envie de montrer des choses plus ou moins pertinentes sur lesquelles les gens peuvent peuvent se projeter et avec la satisfaction personnelle et l'intime conviction que si les gens procèdent de cette façon-là, avec les tips que je peux leur donner, qui sont moi-même des tips que j'ai appris à mes

dépens, c'est-à-dire que le côté euh d'avoir une base SQL sur ton site internet, euh comment fonctionne un hébergeur, euh comment fonctionne FileZilla et cetera, pourquoi une arborescence est préférable à un main.js de 38000 lignes de code, euh parce que je suis passé par ces galères-là avec l'IA, en mode c'est trop beau, trop simple et tout. Mais quand tu retravailles ton sujet,

quand tu tu ben non, mais parce que quand tu es pointilleux sur les détails, tu vas jusqu'au bout du truc avant de pouvoir le le le le sortir. Moi, personnellement, c'est comme ça que je fonctionne. Et l'idée, c'est que normalement, quand tu es pointilleux, tu tu tu vas toujours un petit peu au bout du projet, tu ? Mais il y a un moment euh moi, je me suis rendu compte que euh si tu veux,

mon IA, elle était pas capable de de juste changer une couleur sur les les premières esquisses de mon site en local, parce que ça elle bouffait tous ses tokens juste à essayer de lire le main JS. Tu ? Donc après je me dis [&nbsp;__&nbsp;] merde, euh pourquoi ça fonctionne ? J'ouvre Open Code, tac tac tac, je mets le bidule dans le bidule, j'ouvre deux clics et là, je mets le nez dans le moteur

pour voir vraiment. Et je me dis [&nbsp;__&nbsp;] c'est vraiment est-ce que c'est normal d'avoir un truc aussi ? Genre tu tu scrolles à l'infini, vraiment, dans tes lignes de code. Que je vous montre juste ici. Si tu scrolles à l'infini, à droite là, c'est Du coup l'IA mais tu m'étonnes qu'elle a galéré. Parce que elle en fait, euh un token tout simplement, c'est euh entre

quatre à cinq lettres. Donc quand elle lit quelque chose par exemple cette phrase là, je sais pas, faudrait la découper pour être exact, mais ça doit prendre allez six ou sept tokens. Juste cette cette phrase là. Mais pour arriver à changer la couleur qui se trouve bah là, color bon bah tu es [&nbsp;__&nbsp;] en fait, parce que tu gaspilles énormément de tokens.

Tandis que si tu lui demandes avec une arborescence et une orchestration d'aller te changer ta couleur sur ta front page il va aller dans ton CSS, dans ton style choper cette ligne là changer la couleur, y inscrire la la valeur qui correspond à la couleur que tu souhaites et paf, c'est réglé. Et ça t'a coûté que dalle. Enfin tu as économisé énormément de de de de

tokens et de contexte pour le coup. Enfin c'est Enfin je préfère en parler comme ça d'être avec des même si c'est des illustrations de merde que j'ai faites à l'arrache vite sur chat GPT, mais euh et qui sont très peu originales euh et que tout le monde que tout le monde utilise parce que enfin c'est pareil. On va pas se on va pas se mentir, il y a quand même des médias qui sont passés à la

trappe, comme les les illustrateurs ou euh ou ce genre de choses. Parce que aujourd'hui quand tu veux faire une miniature YouTube, enfin moi je fais comme tout le monde, je la balance sur chat GPT, je prends une un screen de ma tête pendant la vidéo, du sujet duquel on va parler, ma charte visuelle, tac, et chat GPT en 2 secondes 30 me propose euh une miniature qu'ensuite après je lui

demande de retravailler ou non en fonction euh en fonction du délire. Mais euh j'avoue que je manque d'originalité parce que c'est ce qu'on arrête pas de voir en fait sur YouTube. Et même mon site internet, quand on voit le front page de mon site internet, même s'il est bien codé, qu'il est quand même assez assez fourni et cetera, il y a quand même énormément de euh

de liens reconnaissables avec tous les sites qu'on peut retrouver sur le web que les gens ont pu pondre en web codant avec avec Claude. C'est pas spécialement un mal parce que enfin euh ce que je veux dire par là, c'est que c'est quand même joli, c'est c'est c'est c'est fluide, c'est machin, c'est truc. On le retrouve plus ou moins partout. Est-ce que par originalité, il faudrait revoir

absolument tout le CSS du site pour pour avoir un visuel vraiment euh qui soit original à 100 ? Ou est-ce qu'on accepte le fait que bah on est comme tout le monde hein, on bosse avec Claude euh mais on va dans le délire. C'est-à-dire que on bosse avec Claude, c'est assumé, ? Maintenant, on bosse avec Claude. On le guide bien, on le structure comme il faut. C'est pas en mode

"Et je te fais Minecraft en un prompt." D'accord, vas-y, ça c'est tout le monde peut le faire. Par contre va ajouter des modes à ton Minecraft dans ton un seul prompt là. [grognement] Va retravailler derrière pendant 6 mois sur ce projet-là. C'est c'est ingérable. Ingérable. Parce que c'est pas structuré. Donc si tu le demandes de base, c'est faisable. Mais encore une fois,

la guerre du "Ouais en un prompt, on peut faire ça ça ça ça ça ça ça." Je vois pas qui ça peut intéresser. À part le côté ouais c'est rapide et puis aller vite pour faire pour faire de la merde. Bon on est tous capable de le faire. Il y a un sort très bien là-dessus avant même les humains je suis je suis d'accord mais même avant l'IA on s'en sortait très bien là-dessus. Quand tu fais vite

généralement tu fais de la merde. Mais quand tu pousses le délire encore une fois j'insiste quand tu vas dans le détail que tu essaies d'apprendre le des sujets que tu ne connais pas en passant par l'IA en essayant de la de la contourner aussi c'est-à-dire que quand tu la pompes tu peux lui dire tu peux lui dire qu'elle fait de la merde. Tu peux lui dire qu'elle fait des conneries et que elle

est en train de dormir qu'elle te fait bouffer tes tokens pour rien et cetera parce que des fois c'est ce qui se passe. C'est que elle relâche ses efforts mais tranquille tu vois. Mais non pas tranquille parce que si tu as une idée derrière la tête vraiment c'est un projet structuré et tu es capable de le synthétiser et de le contextualiser pour pouvoir le le le

créer dans ce cas-là ça peut devenir quelque chose de vraiment sympa. Mais pour que ce soit vraiment sympa il faut qu'au minima ce soit réglo quoi fiable tout simplement. Donc donc voilà c'était c'est c'est ouais 30 minutes quand même sur le sujet. Je devais faire court je devais pousser mon coup de gueule ça n'a rien à voir avec la vidéo que j'avais prévu de faire

et c'est pour ça que j'ai demandé à chat de me faire des illustrations vite fait en coup de vent là parce que en fait quand je suis tombé sur ça je me suis dit non non non non faut faut remettre les barres sur les T et les points sur les I parce que là c'est un c'est un théâtre assez l'ouvert quoi. C'est c'est Mais vraiment n'importe quoi. Soyez Soyez vigilant.

Restez créatif. Euh testez. Testez. Faites des des centaines et des centaines de tests même si si il faut si vous n'êtes pas sûr ou quoi en local avant de publier. Euh et surtout garder la main sur la publication. Sur l'hébergement et cetera, apprenez à le faire. Si vous voulez, on je ferai une vidéo où on fera une vidéo avec Hypothèse sur le sujet histoire de de

vraiment comprendre les tenants et les aboutissants de d'un hébergeur pour les pour les sites web et de euh comment ça marche concrètement et qu'est-ce qu'il faut savoir pour que ce pour que ce soit fonctionnel euh sans dépendre de de l'IA parce qu'encore une fois les limites de coûts ou les limites de tokens, ça peut vite nous mettre dans la merde sur nos projets. Et si tu as

une mise à jour à faire à minuit parce que bah ton site, il a planté ou parce que il y a un tu t'es rendu compte d'une bourde mais qu'en fait à minuit, tu as plus de tu as plus de tokens sur ton cloud et que tu dois attendre 5h du mat pour pouvoir lui demander de corriger et de republier et cetera. Faut savoir euh surtout quand on a le la prétention de vendre des formations sur

le sujet. Je vise personne. Mais euh si tu te reconnais il y a peut-être un modèle ou deux à revoir. Pour l'instant, moi je vends pas de formation mais j'avoue que dans moi, mon délire, j'aimerais bien vendre des formations aux vendeurs de formations. Ça, c'est mon goal ultime. Je pense que c'est ce que je voudrais atteindre. C'est euh vendre ouais des des travailler sur des formations à vendre

aux mecs qui justement vendent des formations. Je pense que là, on serait dans le dans le haut du panier. Bref, c'était tout pour moi. Euh si vous êtes d'accord ou pas d'accord, contents ou pas contents, je m'en fous. Non, je rigole. Écrivez-le dans les commentaires. C'est pas que je m'en fous mais je serai content de les lire. On pourra même on pourra même en discuter. Je pourrais

refaire une vidéo là-dessus et cetera. Euh j'espère avoir frustré personne dans tout ça. Le but du jeu, c'est pas d'être méchant encore une fois, c'est pas d'être d'être négatif ou de tacler ou quoi. C'est pour ça que j'ai j'ai j'ai je n'ai cité aucun nom et que et que je n'ai rien dit euh sur l'identité ou quoi du youtubeur que j'ai pu regarder et qui m'a donné envie

de de réaliser cette petite vidéo. Mais euh je veux vraiment mettre l'accent sur la la la veille qu'il faut adopter euh derrière le fait de vouloir faire des choses. C'est faire des choses faciles. C'est c'est OK. Faire des choses fiables Faire des choses fiables, simplement, c'est une autre histoire. Et c'est c'est réalisable. Mais ça demande du travail. Dire "Ouais euh

Non, mais moi je suis web codeur, je fais plein de trucs." Bon, ben bienvenue dans le nouveau monde, c'est ce que tout le monde fait. Maintenant dire "Bon, ben avec l'IA en fait, je touche à tel tel tel tel tel domaine et je suis capable d'apprendre tel tel tel tel tel chose de base parce que j'estime que avoir 30 % des connaissances globales, c'est mieux que

avoir 0 % et tout déléguer à l'IA hein et surtout avoir de la créativité, des idées et euh et être en mesure de les synthétiser pour pouvoir les les exécuter euh avec l'aide, bien évidemment, de l'intelligence artificielle. Mais c'est pas magique, hein. Je je je vraiment je tiens le répéter, on est loin de Skynet, on est loin de l'AGI et cetera. On est très limité euh en terme de

d'utilisation, je dirais. Euh On n'est pas limité en terme de créativité. Ça c'est c'est nous qui qui en décidons. Si on a envie de mettre à bout des projets, on peut le faire. Mais ça nécessite du travail. Faut en être conscient. Il y a ou ? Et et aujourd'hui, c'est un enjeu de savoir maîtriser à minima euh les choses qu'on peut déléguer euh à l'intelligence artificielle et comment

s'en servir de façon simple intuitive mais fiable. En deux mots. Mais virgule fiable. Parce que la fiabilité c'est c'est ce qui nous reste. C'est ce qui nous permet de savoir si c'est de la merde ou non. Enfin bref, je me je je suis peut-être un petit peu trop long là-dessus. On va couper au plus court. Merci beaucoup d'avoir regardé. N'hésite pas à lâcher un commentaire, un petit

like, ça me ferait très plaisir ou un dislike si tu es pas d'accord ou un commentaire si tu es pas d'accord. Ne dislike pas, c'est pas gentil. Euh si tu es pas content ou pas d'accord, écris-le en commentaire. On pourra au pire des cas en discuter et et en reparler dans une autre vidéo. Et euh et je serai d'accord pour ouvrir mon esprit à d'autres d'autres d'autres

idées ou d'autres process. Mais là j'avoue que non, ça m'a fumé quoi. Le le côté vendeur de formation à deux balles qui maîtrise pas son sujet c'est n'importe quoi. C'est n'importe quoi. Et je ça fait peur parce que faut faut pas non plus se dire enfin se mettre en tête qu'on peut faire tout et n'importe quoi. Il y a quand même des règles à respecter. Il y a des des

process et des façons de faire des choses. Et ça demande un peu de logique. Mais dans un monde où la logique est une qualité rare, je serai très très très heureux que si tu te reconnais dans cette vidéo aussi que tu penses à peu près dans les mêmes lignes que moi que tu t'abonnes on n'est pas beaucoup hein, on est on est pas nombreux sur cette planète à à visiblement à réfléchir. Donc si tu

penses que toi aussi tu tu réfléchis ou si tu as envie de réfléchir avec moi, avec nous tu es le bienvenu. Tu peux t'abonner, lâcher ton petit commentaire, ton petit like et puis et puis on se retrouve pour une prochaine vidéo pour un autre sujet. Et je suis désolé hein si j'ai brusqué quelqu'un, vraiment c'était pas le but. mais euh il fallait remettre les bases, quoi.

Enfin, ce que je pense être les bases. Ciao tout le monde, à la prochaine. Abonnez-vous. [musique]
