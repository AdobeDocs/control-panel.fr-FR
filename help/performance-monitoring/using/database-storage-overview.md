---
product: campaign
solution: Campaign
title: Vue d’ensemble de l’espace de stockage
description: Découvrez comment surveiller, dans le panneau de contrôle, les différentes ressources Campaign qui occupent de l’espace de base de données sur vos instances.
feature: Control Panel, Monitoring
role: Admin
level: Experienced
exl-id: bb9e1ce3-2472-4bc1-a82a-a301c6bf830e
TQID: 'https://experienceleague.adobe.com/3zcScy61C5LHsWM86WWWuy0uic-pdNQGKc0qY7ewwOQ'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
feature_v2:
  - id: ae9127b0-c11d-467b-903d-a84cef43f6ed
    internal-label: Control Panel
  - id: c5474392-5419-4296-9e41-f6f4ce4f6e9b
    internal-label: Administration
subfeature_v2:
  - id: e519a22f-a06a-42fc-9d09-d78a3ab2c434
    internal-label: Monitoring guidelines
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
level_v2:
  - id: d378ca77-2da1-4f39-ad92-1917fe974a38
    internal-label: Experienced
source-git-commit: b2723b0683a305a992b710a37a3e47927e1fb65e
workflow-type: tm+mt
source-wordcount: '180'
ht-degree: 100%
---
# Vue d’ensemble de l’espace de stockage {#storage-overview}

>[!CONTEXTUALHELP]
>id="cp_dbdetails_storagedetails"
>title="À propos de la vue d’ensemble de l’espace de stockage"
>abstract="Dans cet onglet, vous trouverez des informations détaillées sur les différentes ressources de Campaign qui consomment de l’espace sur la base de données."

La zone **[!UICONTROL Présentation de l’espace de stockage]** contient une représentation graphique de l’espace occupé par :

* **[!UICONTROL Ressources du système]**

  Notez que si les ressources du système consomment une grande partie de l’espace de la base de données, nous recommandons de contacter l’assistance clientèle.

* **[!UICONTROL Tables d’usine]** fournies par défaut avec vos instances Campaign
* **[!UICONTROL Tables temporaires]** créées par les workflows et les diffusions
* **[!UICONTROL Tables à configurer]** générées après la création de ressources personnalisées

![](assets/database-storage-overview.png)

Cliquez sur le bouton **[!UICONTROL Afficher les détails]** pour obtenir davantage de détails sur les différentes ressources qui consomment de l’espace de base de données.

Vous pouvez utiliser la liste déroulante pour affiner votre recherche et afficher les tableaux d’un type de ressource spécifique uniquement (workflows, diffusions, destinataires).

![](assets/database-storage-details.png)

Notez que cet écran vous permet également de surveiller les paramètres de workflow qui peuvent nécessiter une attention particulière pour éviter tout problème sur vos instances. En savoir plus à ce propos sur [cette page](workflow-monitoring.md).
