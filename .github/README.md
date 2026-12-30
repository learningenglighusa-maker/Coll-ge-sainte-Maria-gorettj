# Plateforme du Collège Sainte Maria Goretti

## Choix techniques
- **Flask + pages rendues par le serveur** : une seule langue côté serveur, pages légères pour les téléphones, pas de compilation.
- **SQLite** : gratuit, un seul fichier, suffisant pour un établissement. Passer à PostgreSQL si plusieurs serveurs deviennent nécessaires (le SQL est concentré dans les modules Python, à adapter).
- **Documents hors du dossier public**, noms aléatoires, type vérifié par le contenu, accès contrôlé.
- **Aucune ressource externe** (polices et images locales).

## Structure
    app/__init__.py      configuration, en-têtes de sécurité, erreurs, maintenance
    app/db.py            schéma et données initiales
    app/security.py      CSRF, rôles, limitation des essais, fichiers
    app/public.py        pages publiques, recherche, API /api/classes
    app/inscription.py   inscription, suivi, espace parent
    app/admin.py         administration
    app/cli.py           comptes, sauvegarde, restauration
    app/templates/ app/static/
    tests/test_app.py    run.py    wsgi.py

## Installation et lancement local (Python 3.10+)
    python -m venv venv
    source venv/bin/activate          # Windows : venv\Scripts\activate
    pip install -r requirements.txt
    flask --app run demo-admin        # affiche un compte de test (local seulement)
    python run.py                     # http://127.0.0.1:5000  (administration : /admin/)

Tests : `python -m pytest -q`

## Mise en ligne
1. Choisir un hébergeur avec **disque persistant** et HTTPS (VPS, ou PythonAnywhere ; vérifier les conditions actuelles).
   Un hébergement à disque temporaire effacerait les dossiers à chaque redémarrage.
2. Copier `.env.example` en `.env` : `APP_ENV=production`, `SECRET_KEY` longue et aléatoire, `DATA_DIR` hors du code, `PROXY=1` si un proxy est devant.
3. `pip install -r requirements.txt`, puis `flask --app run creer-admin`.
4. Lancer `gunicorn -w 2 -b 127.0.0.1:8000 wsgi:app` derrière Nginx (`client_max_body_size 30m;`). Sur PythonAnywhere, pointer le fichier WSGI vers `wsgi.application`.
5. Ne jamais lancer `demo-admin` en ligne.

## Sauvegarde et restauration
    flask --app run sauvegarde
    flask --app run restaurer chemin/goretti-AAAAMMJJ-HHMMSS.zip
Planifier la sauvegarde chaque jour (cron) et **copier le fichier hors du serveur**. Les archives ne sont pas chiffrées.

## À faire confirmer par la direction
- [ ] Histoire (1994, Isidore Bakanja ; 2002) puis cocher « Publier l'histoire » dans Réglages
- [ ] Noms et fonctions de la direction (menu Direction, non publiés pour l'instant)
- [ ] Téléphone, e-mail, WhatsApp, horaires officiels
- [ ] Conditions d'admission, documents obligatoires, places par classe, options ouvertes
- [ ] Textes rédigés à valider : vision éducative, description des valeurs, objectifs et débouchés des options, FAQ
- [ ] Politique de confidentialité, durée de conservation des dossiers, conformité au droit congolais
- [ ] Fichier original du logo (l'emblème actuel est découpé dans la photo)
- [ ] Autorisation d'utiliser la photo marquée SkyDigitalHub

## Limites de cette version
- Pas de SMS ni d'e-mail (le changement de statut, dans `app/admin.py`, est le point où les brancher).
- Pas de paiement en ligne.
- Mot de passe parent oublié : un administrateur le réinitialise dans « Comptes ».
- Pas de suppression d'un dossier depuis l'interface (archivage seulement).
- Pas d'antivirus sur les fichiers reçus, pas de double authentification.
- Non testé sur iPhone réel ni avec un hébergeur réel.
