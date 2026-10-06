---
product: campaign
solution: Campaign
title: Supprimer la délégation des sous-domaines
description: Découvrez comment supprimer la délégation des sous-domaines à Adobe.
feature: Control Panel, Subdomains and Certificates
role: Admin
level: Experienced
exl-id: 517818c9-8557-49fd-b49c-b98b60e48f1c
TQID: 'https://experienceleague.adobe.com/1PSG6lEWpdKabuTMelwKAPnMjK2nBT-ygtKuSqEGZd8'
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
source-wordcount: '833'
ht-degree: 100%
---
# Supprimer la délégation de sous-domaines à Adobe {#remove-delegated--subdomains}

>[!CONTEXTUALHELP]
>id="cp_subdomain_undelegate"
>title="Supprimer la délégation de sous-domaine"
>abstract="Cet écran vous permet de supprimer la délégation d’un sous-domaine à Adobe. Notez que ce processus ne peut pas être annulé et qu’il est irréversible tant que son exécution n’est pas terminée.<br><br>Si vous essayez de supprimer la délégation d’un domaine principal de l’instance sélectionnée, il vous sera demandé de choisir le domaine qui le remplacera."

Le panneau de contrôle vous permet de supprimer la délégation d’un sous-domaine qui a été entièrement délégué à Adobe ou délégué à l’aide de CNAME.

## Remarques importantes {#important}

Avant de poursuivre, examinez attentivement les impacts qui se produisent une fois le processus de suppression déclenché :

* Une fois le processus déclenché, la suppression de la délégation de sous-domaine ne peut plus être annulée et est irréversible tant que l’exécution du processus n’est pas terminée.
* Aucune autre délégation de sous-domaine ne peut être supprimée lorsqu’un processus similaire sur un autre sous-domaine est en cours.
* Une délégation supprimée sur un sous-domaine ne peut pas être déléguée à nouveau dans les 3 jours suivant sa suppression.

## Supprimer la délégation d’un sous-domaine {#steps}

Pour supprimer la délégation d’un sous-domaine à Adobe, procédez comme suit :

1. Cliquez sur le bouton représentant des points de suspension en regard de la délégation de domaine à supprimer, puis sélectionnez **[!UICONTROL Supprimer la délégation]**.

   ![](assets/undelegate-subdomain.png)

1. Consultez la clause d’exclusion de responsabilité et reconnaissez la suppression de la délégation de domaine à Adobe.

1. Consultez les informations concernant l’instance à laquelle le sous-domaine est associé, y compris les affinités IP associées et les configurations de marque.

   Si vous supprimez la délégation du domaine principal pour l’instance sélectionnée, vous devez choisir le domaine qui le remplacera à l’aide de la liste **[!UICONTROL Domaine de remplacement]**.

   Cliquez sur **[!UICONTROL Suivant]** pour procéder à la suppression.

   ![](assets/undelegate-subdomain-details.png)

1. Si vous supprimez une délégation de type CNAME ou que vous remplacez un domaine principal par un domaine délégué à l’aide de CNAME, vous êtes invité(e) à réaliser une **[!UICONTROL Action]** supplémentaire et à gérer les enregistrements DNS. [En savoir plus dans cette section](#dns)

1. Examinez le résumé qui s’affiche. Pour confirmer la suppression, saisissez l’URL du domaine pour lequel vous souhaitez supprimer la délégation, puis cliquez sur **[!UICONTROL Envoyer]**.

   ![](assets/undelegate-submit.png)

Une fois la suppression de la délégation initiée, le traitement en attente s’affiche dans les logs de traitement jusqu’à ce qu’il soit terminé.

![](assets/undelegate-job.png)

## Gestion des enregistrements DNS {#dns}

Pour configurer une délégation de domaine à l’aide de CNAME dans le panneau de contrôle, vous devez ajouter des enregistrements spécifiques sur votre serveur DNS. [Découvrez comment configurer des sous-domaines à l’aide de CNAME](setting-up-new-subdomain.md#use-cnames).

Lors de la suppression d’une délégation de type CNAME, vous devez **supprimer ces enregistrements DNS** de votre serveur pour éviter tout problème. En outre, si vous souhaitez supprimer la délégation d’un sous-domaine principal et le remplacer par un domaine délégué à l’aide de CNAME, vous devrez peut-être **ajouter des enregistrements DNS** sur votre serveur, en fonction des affinités IP définies pour le sous-domaine.

Le tableau ci-dessous répertorie la ou les actions à effectuer en fonction du type de délégation que vous supprimez et de celui utilisé pour configurer le domaine de remplacement.

| Délégation supprimée | Délégation de domaine de remplacement | Action requise |
|  ---  |  ---  |  ---  |
| CNAME | Aucun domaine de remplacement | Supprimer les enregistrements DNS |
| CNAME | CNAME | Supprimer des enregistrements DNS<br/>Ajouter des enregistrements DNS *(facultatif en fonction des affinités IP)* |
| CNAME | Complet | Supprimer les enregistrements DNS |
| Complet | Aucun domaine de remplacement | Aucune action requise |
| Complet | CNAME | Ajouter des enregistrements DNS *(facultatif en fonction des affinités IP)* |
| Complet | Complet | Aucune action requise |

{style="table-layout:auto"}

Si l’une de ces actions est requise pour supprimer la délégation, une étape **[!DNL Action]** supplémentaire s’affiche avant de confirmer la suppression de la délégation. Cet écran répertorie les enregistrements DNS à supprimer ou à ajouter, selon le contexte.

![](assets/action-step.png)

### Supprimer les enregistrements DNS

1. Accédez au serveur DNS et supprimez les enregistrements répertoriés dans le panneau de contrôle.
1. Revenez au panneau de contrôle et cliquez sur **[!UICONTROL Suivant]** pour supprimer la délégation.

### Ajouter des enregistrements DNS

1. Accédez au serveur DNS et ajoutez les enregistrements répertoriés dans le panneau de contrôle.
1. Attendez que les enregistrements aient été ajoutés.
1. Revenez au panneau de contrôle et cliquez sur **[!UICONTROL Vérifier]**.
1. Une fois l’ajout des enregistrements vérifié, cliquez sur **[!UICONTROL Suivant]** pour supprimer la délégation.

## Codes d’erreur {#FAQ}

Cette section répertorie les messages d’erreur que vous pouvez rencontrer lors de la tentative de suppression de la délégation d’un sous-domaine :

| Code d’erreur | Message | Description |
|  ---  |  ---  |  ---  |
| 8002 | Impossible de supprimer le domaine délégué demandé en raison d’une demande similaire en cours. Réessayez dans 3 jours | Un traitement de suppression de délégation de sous-domaine est déjà en cours pour l’instance sélectionnée. Patientez 3 jours pour lancer un nouveau traitement de suppression. |
| 8003 | La suppression du domaine délégué demandé n’est pas prise en charge pour cette instance. | La suppression de la délégation n’est pas prise en charge pour le sous-domaine sélectionné en raison d’un problème technique. Contactez l’assistance clientèle. |
| 8004 | La suppression du domaine délégué demandé n’est pas autorisée, car il n’y a qu’un seul domaine dans cette instance. | Un seul sous-domaine a été délégué pour l’instance sélectionnée. La suppression de la délégation n’est pas autorisée. |
| 8005 | La suppression du domaine délégué demandé n’est pas prise en charge pour cette configuration. | La suppression de la délégation n’est pas prise en charge pour le sous-domaine sélectionné en raison d’un problème technique. Contactez l’assistance clientèle. |
| 8006 | La suppression du domaine délégué demandé n’est pas autorisée pour des raisons inconnues. Contactez l’assistance clientèle. | La suppression de la délégation n’est pas prise en charge pour l’instance sélectionnée en raison de problèmes inconnus, contactez l’assistance clientèle. |
