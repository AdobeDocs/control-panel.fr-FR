---
product: campaign
solution: Campaign
title: Autorisations d’URL
description: Découvrez comment gérer les autorisations d’URL dans le Panneau de contrôle
feature: Control Panel, Access Management
role: Admin
level: Intermediate
exl-id: a7df90da-a2ce-409f-9bc3-c7d4fa3024c8
TQID: 'https://experienceleague.adobe.com/YpWJsO1HDrqQ3FIV8zruodDfBwSxYa7nWoKLOnhdhBw'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
feature_v2:
  - id: ae9127b0-c11d-467b-903d-a84cef43f6ed
    internal-label: Control Panel
  - id: c5474392-5419-4296-9e41-f6f4ce4f6e9b
    internal-label: Administration
subfeature_v2:
  - id: efa38731-2723-4334-8d8b-a778af834835
    internal-label: Access management
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
level_v2:
  - id: b5a62a22-46f7-4f0d-b151-3fc640bef588
    internal-label: Intermediate
topic_v2:
  - id: d095671a-1355-40aa-8b5f-06c33c68080b
    internal-label: Security
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
  - id: f4e6943a-c91a-4134-a2c7-f4f20cfff2f0
    internal-label: Privacy
source-git-commit: b2723b0683a305a992b710a37a3e47927e1fb65e
workflow-type: tm+mt
source-wordcount: '632'
ht-degree: 100%
---
# Autorisations d’URL {#url-permissions}

>[!CONTEXTUALHELP]
>id="cp_instancesettings_urlpermissions"
>title="À propos des autorisations d’URL"
>abstract="Gérez les URL auxquelles vos instances Adobe Campaign peuvent se connecter."
>additional-url="https://images-tv.adobe.com/mpcv3/91206a19-d9af-4b6a-8197-0d2810a78941_1563488165.1920x1080at3000_h264.mp4" text="Regarder une vidéo de démonstration"

## À propos des autorisations d’URL {#about-url-permissions}

>[!IMPORTANT]
>
>Cette fonctionnalité est disponible uniquement pour les instances Campaign v7/v8 à partir du build 8850. Si vous utilisez un build précédent, vous devez effectuer la mise à niveau pour utiliser cette fonctionnalité.

La liste par défaut des URL pouvant être appelées par des codes JavaScript (workflows, etc.) par vos instances Campaign est limitée. Il s’agit des URL qui permettent à vos instances de fonctionner correctement.

Par défaut, les instances ne sont pas autorisées à se connecter à des URL externes. Le Panneau de contrôle permet d’ajouter des URL externes à la liste des URL autorisées afin que votre instance puisse s’y connecter. Vous pouvez ainsi connecter vos instances Campaign à des systèmes externes, comme des serveurs SFTP ou des sites Web, afin d’activer le transfert de fichiers et/ou de données.

Une fois qu’une URL est ajoutée, elle est référencée dans le fichier de configuration de l’instance (serverConf.xml).

![](assets/do-not-localize/how-to-video.png) [Découvrez cette fonctionnalité en vidéo](https://experienceleague.adobe.com/docs/campaign-classic-learn/control-panel/instance-settings/adding-url-permissions.html?lang=fr#instance-settings)

**Rubriques connexes :**

* [Configuration du serveur Campaign](https://experienceleague.adobe.com/docs/campaign-classic/using/installing-campaign-classic/additional-configurations/configuring-campaign-server.html?lang=fr)
* [Protection des connexions sortantes](https://experienceleague.adobe.com/docs/campaign-classic/using/installing-campaign-classic/security-privacy/server-configuration.html?lang=fr#outgoing-connection-protection)

## Bonnes pratiques {#best-practices}

* Ne connectez pas votre instance Campaign à des sites web/serveurs auxquels vous ne souhaitez pas vous connecter.
* Supprimez les URL que vous n’utilisez plus. Sachez toutefois que si une autre partie de votre entreprise se connecte toujours à l’URL que vous avez supprimée, personne ne pourra l’utiliser.
* Le Panneau de contrôle prend en charge les protocoles **http**, **https** et **sftp**. La saisie d’URL ou de protocoles non valides entraînera des erreurs.

## Gestion des autorisations d’URL {#managing-url-permissions}

>[!CONTEXTUALHELP]
>id="cp_instancesettings_url_add"
>title="Définition des URL"
>abstract="Ajoutez des URL pour autoriser les connexions à votre instance Campaign."

Pour ajouter une URL à laquelle votre instance peut se connecter, procédez comme suit :

1. Ouvrez la carte **[!UICONTROL Paramètres des instances]** pour accéder à l’onglet **[!UICONTROL Autorisations d’URL]**.

   >[!NOTE]
   >
   >Si la vignette Paramètres des instances n’est pas visible sur la page d’accueil du Panneau de contrôle, cela signifie que votre [identifiant de l’organisation](https://experienceleague.adobe.com/docs/core-services/interface/administration/organizations.html?lang=fr) n’est associé à aucune instance Adobe Campaign.
   >
   >L’onglet <b><span class="uicontrol">Autorisations d’URL</span></b> répertorie toutes les URL externes auxquelles votre instance peut se connecter. Cette liste ne comprend pas les URL requises pour que Campaign fonctionne (par exemple, les connexions entre les éléments d’infrastructure).

1. Dans le volet gauche, sélectionnez l’instance de votre choix, puis cliquez sur le bouton **[!UICONTROL Ajouter une URL]**.

   ![](assets/add_url1.png)

   >[!NOTE]
   >
   >Toutes vos instances Campaign s’affichent dans la liste du volet gauche.
   >
   >La gestion des autorisations d’URL étant réservée aux instances Campaign v7/v8, le message « Instance non applicable » s’affiche si vous sélectionnez une instance Campaign Standard.

1. Saisissez l’URL à autoriser, avec le protocole associé (http, https ou sftp).

   >[!NOTE]
   >
   >Il est possible d’autoriser plusieurs instances à se connecter à l’URL. Pour cela, ajoutez-les directement à partir du champ Instance(s) en saisissant leur première lettre.

   ![](assets/add_url2.png)

1. L’URL est ajoutée à la liste. Vous pouvez maintenant vous y connecter.

   >[!NOTE]
   >
   >Les caractères « /.* » sont automatiquement ajoutés à la fin de l’URL saisie après sa validation, afin de couvrir toutes les sous-pages de la page saisie.

   ![](assets/add_url_listnew.png)

Vous pouvez supprimer une URL à tout moment en la sélectionnant et en cliquant sur le bouton **[!UICONTROL Supprimer l’URL]**.

Souvenez-vous que si vous supprimez une URL, votre instance ne pourra plus la rappeler.

## Questions courantes {#common-questions}

**J’ai ajouté une URL, mais mon instance ne parvient toujours pas à s’y connecter. Pourquoi ?**

Dans certains cas, les URL auxquelles vous essayez de vous connecter nécessitent un ajout aux listes autorisées, la saisie d’un mot de passe ou une autre forme d’authentification. Le Panneau de contrôle ne gère pas d’authentification supplémentaire.
