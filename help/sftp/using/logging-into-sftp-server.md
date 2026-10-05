---
product: campaign
solution: Campaign
title: Connexion à votre serveur SFTP
description: Découvrez comment vous connecter à votre serveur SFTP
feature: Control Panel, SFTP Management
role: Admin
level: Experienced
exl-id: 713f23bf-fa95-4b8a-b3ec-ca06a4592aa3
TQID: 'https://experienceleague.adobe.com/m02LjIAF8WJEB3TTSerLtktGejxwoDFu7HfGUpYsYok'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
feature_v2:
  - id: ae9127b0-c11d-467b-903d-a84cef43f6ed
    internal-label: Control Panel
  - id: c5474392-5419-4296-9e41-f6f4ce4f6e9b
    internal-label: Administration
subfeature_v2:
  - id: e8445399-14db-4931-a0bb-477780230387
    internal-label: SFTP Management
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
level_v2:
  - id: d378ca77-2da1-4f39-ad92-1917fe974a38
    internal-label: Experienced
source-git-commit: b2723b0683a305a992b710a37a3e47927e1fb65e
workflow-type: tm+mt
source-wordcount: '357'
ht-degree: 100%
---
# Connexion à votre serveur SFTP {#logging-into-sft-server}

Les étapes ci-dessous expliquent comment connecter votre serveur SFTP via votre application cliente SFTP.

![](assets/do-not-localize/how-to-video.png)[ Découvrez cette fonctionnalité en vidéo](https://video.tv.adobe.com/v/34770?captions=fre_fr&quality=12)

Avant de vous connecter au serveur, vérifiez les points suivants :

* Votre serveur SFTP est **hébergé par Adobe**.
* Votre **nom d’utilisateur** a été configuré pour le serveur. Vous pouvez vérifier ces informations directement dans le Panneau de contrôle, dans l’onglet **Gestion des clés** de la carte SFTP.
* Vous disposez d’une **paire de clés privée et publique** pour vous connecter au serveur SFTP. Pour plus d’informations sur l’ajout de la clé SSH, consultez [cette section](../../sftp/using/key-management.md).
* Votre **adresse IP publique a été ajoutée à la liste autorisée** sur le serveur SFTP. Dans le cas contraire, consultez [cette section](../../sftp/using/ip-range-allow-listing.md) pour plus d’informations sur la manière d’ajouter votre plage d’adresses IP à la liste autorisée.
* Vous disposez d’un accès à un **logiciel client SFTP**. Vous pouvez consulter votre service informatique pour connaître l’application cliente SFTP qu’il vous recommande d’utiliser ou en rechercher une sur Internet si les politiques de votre entreprise le permettent.

Pour vous connecter à votre serveur SFTP, procédez comme suit :

1. Lancez le Panneau de contrôle, puis sélectionnez l’onglet **[!UICONTROL Gestion des clés]** dans la carte **[!UICONTROL SFTP]**.

   ![](assets/sftp_card.png)

1. Lancez votre application cliente SFTP, copiez-collez l’adresse du serveur depuis le Panneau de contrôle, suivie de « campaign.adobe.com », puis saisissez votre nom d’utilisateur.

   ![](assets/do-not-localize/connect1.png)

1. Dans le champ **[!UICONTROL SSH Private Key]** (Clé privée SSH), sélectionnez le fichier de clé privée stocké sur votre ordinateur. Il correspond à un fichier texte portant le même nom que votre clé publique, sans l’extension « .pub » (par exemple, « enable »).

   ![](assets/do-not-localize/connect2.png)

   Le champ **[!UICONTROL Password]** (Mot de passe) est automatiquement renseigné avec la clé du fichier.

   ![](assets/do-not-localize/connect3.png)

   Vous pouvez vérifier que la clé que vous essayez d’utiliser est enregistrée dans le Panneau de contrôle en comparant l’empreinte numérique de la clé privée ou publique avec celle des clés apparaissant dans l’onglet Gestion des clés de la carte SFTP.

   ![](assets/fingerprint_compare.png)

   >[!NOTE]
   >
   >Si vous utilisez un ordinateur Mac, vous pouvez visualiser l’empreinte numérique de la clé privée stockée sur votre ordinateur en exécutant cette commande :
   >
   >`ssh-keygen -lf <path of the privatekey>`

1. Une fois toutes les informations indiquées, cliquez sur **[!UICONTROL Connect]** (Connexion) pour vous connecter à votre serveur SFTP.

   ![](assets/do-not-localize/sftpconnected.png)
