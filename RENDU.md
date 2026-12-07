# Rendu — Atelier Kubernetes

> Complétez ce fichier au fil de l'atelier, puis faites un commit et un push (voir la section « Rendu » du README).

**Nom / Prénom : Lancar / Alexandre**
**Groupe : RS1**

---

## Exercice 1 — Cluster

1. Combien de nœuds affiche `kubectl get nodes` ? Quel est le rôle de chacun ?
   > 3 nœuds : `k3d-lab-server-0` est le control-plane (le master, il gère le cluster) et `k3d-lab-agent-0` / `k3d-lab-agent-1` sont les workers (ils font tourner les pods). Même vide, le cluster a déjà des pods système dans `kube-system` (coredns, traefik, metrics-server...).
2. Que montre `docker ps` ? Qu'est-ce qu'un « nœud » dans k3d, concrètement ?
   > On voit un conteneur Docker par nœud (server-0, agent-0, agent-1) plus un load balancer (`k3d-lab-serverlb`). Dans k3d, un nœud c'est juste un conteneur Docker qui fait tourner k3s.

## Exercice 2 — Premier déploiement

3. Quels objets Kubernetes ont été créés par `kubectl create deployment` ? (indice : `kubectl get all`)
   > Un Deployment `web`, qui crée un ReplicaSet (`web-68d995574f`), qui crée le pod `web-...`. Le Service `web` vient lui du `kubectl expose`.
4. Vous avez supprimé le pod `web-...` : que s'est-il passé, et pourquoi ?
   > Un nouveau pod a été recréé tout de suite avec un autre nom (`web-68d995574f-vrwxn` est devenu `web-68d995574f-qk2b6`). Le ReplicaSet doit garder 1 pod en vie, donc dès qu'il en manque un, il en relance un autre.

## Exercice 3 — Modifier un conteneur en direct

5. Après suppression du pod, votre message « Bienvenue... » a-t-il survécu ? Pourquoi ?
   > Non, on retombe sur « Welcome to nginx! ». Le système de fichiers d'un conteneur est éphémère : le nouveau pod repart de l'image nginx d'origine, donc ma modif est perdue.
6. Pourquoi le `port-forward` a-t-il cessé de fonctionner après la suppression du pod ?
   > Le `port-forward` vers le Service s'attache en fait à un seul pod. Quand ce pod est supprimé, le tunnel n'a plus de cible et il casse. Il faut le relancer vers le nouveau pod.

## Exercice 4 — Déclaratif

7. Quelle différence entre `kubectl create` et `kubectl apply` ?
   > `create` est impératif : on donne un ordre (« crée ça ») et il plante si l'objet existe déjà. `apply` est déclaratif : on décrit l'état voulu dans un fichier YAML et Kubernetes crée ou met à jour l'objet pour y arriver. On peut le relancer autant de fois qu'on veut.
8. À quoi sert le `selector` d'un Service ? Que se passe-t-il s'il ne correspond à aucun pod ?
   > Il sert à trouver les pods vers lesquels envoyer le trafic, grâce à leurs labels (ici `app: site`). S'il ne correspond à aucun pod, le Service n'a aucun endpoint (`kubectl get endpoints` est vide) et le site ne répond pas.

## Exercice 5 — Scaling & mises à jour

9. Sur quels nœuds se trouvent vos 3 réplicas ? Collez la sortie de `kubectl get pods -l app=site -o wide`.
   ```
   NAME                    READY   STATUS    RESTARTS   AGE     IP          NODE               NOMINATED NODE   READINESS GATES
   site-5cc664db9c-4bpzw   1/1     Running   0          3m35s   10.42.2.7   k3d-lab-server-0   <none>           <none>
   site-5cc664db9c-g9v8x   1/1     Running   0          3m20s   10.42.1.7   k3d-lab-agent-1    <none>           <none>
   site-5cc664db9c-zp8f9   1/1     Running   0          3m29s   10.42.0.9   k3d-lab-agent-0    <none>           <none>
   ```
   > Un pod sur chaque nœud : server-0, agent-0 et agent-1. Kubernetes les a répartis tout seul (dans k3d, le server peut aussi recevoir des pods).
10. Avec l'image `nginx:9.99`, quel statut avait le pod ? Quelle commande vous a donné la cause ?
    > `ErrImagePull` puis `ImagePullBackOff`. `kubectl describe pod -l app=site` donne la cause : `docker.io/library/nginx:9.99: not found`, la version n'existe pas.
11. Pendant la panne, le site restait-il accessible ? Pourquoi ?
    > Oui. Avec le rolling update, Kubernetes ne supprime les anciens pods que quand les nouveaux sont prêts. Le nouveau pod n'a jamais démarré, donc les anciens pods en `nginx:1.28` ont continué à servir le site.

## Exercice 6 — Portainer & Mario

12. URL publique de votre Mario :
    > https://reimagined-garbanzo-vxw6p4x64pj2w5wv-8585.app.github.dev/
13. Retrouvez le Deployment `mario` en ligne de commande. Portainer et `kubectl` parlent-ils au même composant ? Lequel ?
    > Oui, `kubectl get deploy mario` le retrouve bien. C'est un Deployment normal, Portainer a juste ajouté des labels `io.portainer.*`. Portainer et `kubectl` parlent tous les deux à l'API Server de Kubernetes, donc ils voient et modifient les mêmes objets.

## Bonus (facultatif)

14. Bonus réalisés et remarques :
    > - A : Ingress vers le Service `site` (port 80). Le site marche sur le port 8081, même en supprimant des pods, parce que l'Ingress passe par le Service et pas par un seul pod.
    > - B : ajout d'une `readinessProbe` sur `/` et de limites de ressources. Avec `/nope`, nginx répond 404, donc les pods ne sont jamais prêts et ne reçoivent pas de trafic.
    > - C : le `drain` vide `agent-0` et les pods sont recréés sur les autres nœuds. Après le `uncordon`, ils ne reviennent pas tout seuls : Kubernetes ne déplace pas des pods qui tournent déjà.
    > - D : namespace `prod` créé avec une deuxième copie du site. Les noms sont les mêmes que dans `default` sans conflit, chaque namespace est isolé.

---

**Score obtenu avec `./scripts/check.sh` :** 18 / 18
