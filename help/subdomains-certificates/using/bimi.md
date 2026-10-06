---
product: campaign
solution: Campaign
title: Ajouter des enregistrements BIMI
description: Découvrez comment ajouter un enregistrement BIMI pour un sous-domaine.
feature: Control Panel, Subdomains and Certificates
role: Admin
level: Experienced
exl-id: eb7863fb-6e6d-4821-a156-03fee03cdd0e
TQID: 'https://experienceleague.adobe.com/gdmtHgMWI-8y3w6uzXdNxOatrjJMDdp6EWLuXz1mhhg'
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
topic_v2:
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: f4e6943a-c91a-4134-a2c7-f4f20cfff2f0
    internal-label: Privacy
source-git-commit: b2723b0683a305a992b710a37a3e47927e1fb65e
workflow-type: tm+mt
source-wordcount: '543'
ht-degree: 100%
---
# Ajouter des enregistrements BIMI {#dmarc}

## À propos des enregistrements BIMI {#about}

BIMI (Brand Indicators for Message Identification) est une norme du secteur qui permet l’affichage d’un logo approuvé en regard de l’adresse e-mail d’une personne expéditrice dans les boîtes de réception des fournisseurs de messagerie afin d’améliorer la reconnaissance de la marque et la confiance en elle.

Des informations détaillées sur la mise en œuvre de BIMI sont disponibles dans le [Guide des bonnes pratiques en matière de délivrabilité d’Adobe](https://experienceleague.adobe.com/docs/deliverability-learn/deliverability-best-practice-guide/additional-resources/technotes/implement-bimi.html?lang=fr).

![](assets/bimi-example.png){width="70%" align="center"}

## Limites et prérequis {#limitations}

* Les enregistrements SPF, DKIM et DMARC sont indispensables pour créer un enregistrement BIMI.

* L’enregistrement BIMI doit être publié dans DNS. Pour un domaine entièrement délégué, cette action peut être réalisée depuis le panneau de contrôle. [En savoir plus sur les méthodes de configuration des sous-domaines.](subdomains-branding.md#subdomain-delegation-methods)

* Conditions préalables pour les enregistrements DMARC :

  * Le type de politique d’enregistrement du domaine d’organisation doit être défini sur « Quarantaine » ou « Rejeter ». La création d’enregistrement BIMI n’est pas possible avec un type de politique DMARC défini sur « Aucun ».
  * Le pourcentage d’e-mails auxquels la politique DMARC est appliquée doit être de 100 %. BIMI ne prend pas en charge les politiques DMARC avec ce pourcentage défini sur moins de 100 %.

    [Découvrez comment configurer des enregistrements DMARC.](dmarc.md)

## Ajouter un enregistrement BIMI pour un sous-domaine {#add}

Pour ajouter un enregistrement BIMI pour un sous-domaine, procédez comme suit :

1. Dans la liste des sous-domaines, cliquez sur le bouton représentant des points de suspension en regard du sous-domaine souhaité, puis sélectionnez **[!UICONTROL Détails du sous-domaine]**.

1. Cliquez sur le bouton **[!UICONTROL Ajouter un enregistrement TXT]**, puis choisissez **[!UICONTROL BIMI]** dans la liste déroulante **[!UICONTROL Type d’enregistrement]**.

   ![](assets/bimi-add.png)

1. Le champ **[!UICONTROL Sélecteur]** vous permet de spécifier un sélecteur BIMI pour l’enregistrement. Un sélecteur BIMI est un identifiant unique que vous pouvez affecter à un enregistrement BIMI. Vous pouvez ainsi définir plusieurs logos pour un sous-domaine donné. Cette fonctionnalité n’est pas prise en charge pour l’instant par les fournisseurs de messagerie.

1. Dans **[!UICONTROL URL du logo de l’entreprise]**, spécifiez l’URL du fichier SVG contenant votre logo.

1. Bien que l’**[!UICONTROL URL du certificat]** soit facultative, elle est nécessaire pour certains fournisseurs de messagerie tels que Gmail et Apple. Nous vous recommandons donc d’obtenir un certificat VMC pour vraiment tirer parti de BIMI.

   +++Comment obtenir un certificat VMC ?

   Les principales étapes pour obtenir un certificat VMC sont les suivantes :

   1. Enregistrez le logo de votre marque en tant que marque déposée auprès d’un bureau de propriété intellectuelle reconnu par les émetteurs de certificats VMC. Si vous disposez d’une équipe juridique, nous vous recommandons de travailler avec elle pour que votre logo devienne une marque commerciale ou pour vérifier qu’il l’est déjà.

   1. Une fois que vous avez vérifié que votre logo est une marque, contactez l’autorité de certification DigiCert ou Entrust pour demander un certificat VMC.

   1. Une fois votre certificat VMC approuvé, vous recevrez un fichier PEM (Privacy Enhanced Mail) de certificat d’entité. Ajoutez tous les autres certificats intermédiaires que vous obtenez de l’autorité de certification à ce fichier PEM. Chargez le fichier PEM (ainsi que les fichiers ajoutés) sur votre serveur web public et notez l’URL du fichier PEM. Vous utiliserez l’URL dans votre enregistrement TXT BIMI.

   1. Une fois que l’enregistrement BIMI est visible dans la page des détails des sous-domaines pour un sous-domaine particulier, vous pouvez utiliser l’inspecteur BIMI disponible [ici](https://bimigroup.org/bimi-generator/) pour vérifier si l’enregistrement BIMI fonctionne correctement.

   Des informations détaillées sur la mise en œuvre de BIMI sont disponibles dans la [documentation sur la norme BIMI](https://bimigroup.org/implementation-guide/).
   +++

1. Cliquez sur **[!UICONTROL Ajouter]** pour confirmer la création de l’enregistrement BIMI.

Une fois la création de l’enregistrement BIMI traitée (environ 5 minutes), il s’affiche dans l’écran des détails des sous-domaines. [Découvrez comment surveiller les enregistrements TXT pour vos sous-domaines.](gs-txt-records.md#monitor)
