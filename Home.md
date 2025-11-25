# Ici va être liste les étapes d'installation des mise a jour Pour un serveur W11

### D'abord il faut installer le module :

```powershell
Install-PackageProvider -Name NuGet -Force
Install-Module -Name PSWindowsUpdate -Force
Import-Module PSWindowsUpdate
```

> Pourquoi installer les modules ?  --> Parce que Windows Server ne possède pas nativement de commandes PowerShell pour gérer Windows Update.
c'est aussi pour avoir un vrai contrôle admin sur la machine 

### Lister les mises à jour disponibles : 

```powershell
Get-WindowsUpdate
```
> EN listant les maj je vais pouvoir voir quel mise a jour sont disponible, toutes les mise a jour ne sont pas obligatoires mais fortement recommander d'un point de vu sécuritaire, il peut y avoir des conflits a cause de certaines maj dans les serveur Windows.

### Installer les mis à jour : 

```powershell
Install-WindowsUpdate -AcceptAll -AutoReboot
```
> Ici on peux installer les mise a jour, note que j'ai mentionner un `AutoReboot`, personnellement je préfères faires toutes les maj et reboot après les maj, si l'ordinateur veux Reboot il enverra un message dans le CLI pour demander votre autorisation de Reboot taper juste `Y` et il rebootera. 

* Voici des cas spécifique pratique a savoir : 

```powershell
Install-WindowsUpdate -Category "Security Updates" -AcceptAll -AutoReboot
```
> Ici on va installer que les mise a jour de sécurité, mais on peux spécifié d'autre catégories. 

```powershell
Install-WindowsUpdate -KBArticleID KB5034441 -AcceptAll
```
> Ici Par exemple c'est pour faire une mise a jour spécifique 

 
## Pour savoir édit des GPO sur des groupes (non local) voici qlq commandes utiles (sur serveur Windows) : 

### Installer AD DS (rôle Active Directory Domain Services)

```powershell
Install-WindowsFeature AD-Domain-Services -IncludeManagementTools
```

### Installer les outils GPO (Group Policy Management)

```powershell
Install-WindowsFeature GPMC
```
> Cette commande installe `gpmc.msc`.


```powershell
Install-WindowsFeature AD-Domain-Services, GPMC -IncludeManagementTools
```

### Créer un nouveau domaine AD (si c’est la première fois)

```powershell
Install-ADDSForest -DomainName "tondomaine.local" -DomainNetbiosName "TONDOMAINE"
```


