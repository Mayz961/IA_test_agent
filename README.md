# Support Ubefone (non officiel)

Site statique avec une interface de chatbot personnalisee connectee a un agent ElevenLabs en WebSocket.
Le projet presente un assistant support non officiel autour d'Ubefone.

## Fichiers

- `index.html` : page principale avec l'interface de chat MAEL AI.

## Configuration ElevenLabs

L'agent doit etre public et compatible chat texte. Si la connexion echoue, verifier dans ElevenLabs :

- agent publie ;
- mode chat texte active ;
- authentification publique/widget desactivee si necessaire ;
- domaine Vercel autorise si une allowlist est activee.

## Deploiement

1. Creer un repository GitHub.
2. Ajouter `index.html` et ce `README.md`.
3. Importer le repository dans Vercel.
4. Cliquer sur `Deploy`.
