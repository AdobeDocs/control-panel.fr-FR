---
product: campaign
solution: Campaign
title: Gérer les enregistrements TXT
description: Découvrez comment gérer les enregistrements TXT pour vérifier le propriétaire du domaine.
feature: Control Panel, Subdomains and Certificates
role: Admin
level: Experienced
exl-id: 013d6674-0988-4553-a23e-b3ec23da5323
TQID: 'https://experienceleague.adobe.com/G8eirPm9hY0XRZTtMOBpmdwxuo3-Uvdo9LQjiSiElPU'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
feature_v2:
  - id: ae9127b0-c11d-467b-903d-a84cef43f6ed
    internal-label: Control Panel
  - id: a7760dfc-5c44-4d77-bb68-c50b1e265c93
    internal-label: Security and privacy
subfeature_v2:
  - id: f807e46f-d823-43a9-98be-82e0b2f3a05c
    internal-label: Subdomains and certificates
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
level_v2:
  - id: d378ca77-2da1-4f39-ad92-1917fe974a38
    internal-label: Experienced
source-git-commit: b2723b0683a305a992b710a37a3e47927e1fb65e
workflow-type: tm+mt
source-wordcount: '258'
ht-degree: 100%
---
# Commencer avec les enregistrements TXT {#managing-txt-records}

>[!CONTEXTUALHELP]
>id="cp_siteverification_add"
>title="Gérer les enregistrements TXT"
>abstract="Les enregistrements TXT font partie des enregistrements DNS. Ils servent à donner des informations textuelles à propos d’un domaine, que des sources externes pourront lire par la suite. Le panneau de contrôle vous permet d’ajouter trois types d’enregistrements à vos sous-domaines : les enregistrements de vérification de site Google, DMARC et BIMI."

## À propos des enregistrements TXT {#about}

Les enregistrements TXT font partie des enregistrements DNS. Ils servent à donner des informations textuelles à propos d’un domaine, que des sources externes pourront lire par la suite. Le panneau de contrôle vous permet d’ajouter trois types d’enregistrements à vos sous-domaines :

* Les **enregistrements TXT Google** vous permettent d’attester que vous êtes la personne propriétaire de votre domaine, ce qui garantit un taux de réception élevé et un faible taux de spam pour vos e-mails. [Découvrez comment ajouter des enregistrements TXT Google.](managing-txt-records.md)
* Les **enregistrements DMARC** offrent un moyen d’authentifier le domaine de la personne expéditrice et d’empêcher l’utilisation non autorisée du domaine à des fins malveillantes. [Découvrez comment ajouter des enregistrements DMARC.](dmarc.md)
* Les **enregistrements BIMI** vous permettent d’afficher un logo approuvé en regard de vos e-mails dans les boîtes de réception des fournisseurs de messagerie afin d’améliorer la reconnaissance de la marque et la confiance en elle. [Découvrez comment ajouter des enregistrements BIMI.](bimi.md)

## Surveiller les enregistrements de vos sous-domaines {#monitor}

Vous pouvez surveiller tous les enregistrements TXT ajoutés pour chaque sous-domaine en accédant aux détails des sous-domaines.

Dans cet écran, tous les enregistrements de type TXT du sous-domaine sélectionné s’affichent avec, sur leur configuration, les informations de la colonne Valeur. Pour supprimer un enregistrement TXT Google, DMARC ou BIMI, cliquez sur le bouton représentant des points de suspension, puis sélectionnez Supprimer. Vous pouvez également modifier les enregistrements DMARC et BIMI en cas de besoin.

![](assets/txt-records.png)
