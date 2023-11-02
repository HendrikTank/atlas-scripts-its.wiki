# atlas-scripts-its
Sammlung an Scripts für den [Atlas Discord-Bot](https://atlas.bot).

Die Scripts können direkt als .action file importiert werden.


## [Gruppenmanagement](wiki/Gruppenmanagement)
>[!Important]
>Nur berechtigte Nutzer können das Tool nutzen

Beinhaltet eine Kontextmenu Actions, welche den Moderatoren von Lerngruppen die Mitgliederverwaltung ohne `MANAGE ROLES` oder `ADMINISTRATOR` Permission ermöglicht

### [Quelltext und Details](https://github.com/HendrikTank/atlas-scripts-its/blob/main/Gruppe%20hinzufügen_entfernen.action)

```
{responder.ephemeral} 

{if;{user.roles;{$targetId}};includes;{role.id;LernGruppe 1};{=hasGroup;true};{=hasGroup;false}}

[#if;{$hasGroup};==;true]
    {responder.text;{user.nickname;{$targetId}} wurde aus der Gruppe 1 entfernt.}
    {user.removeRole;{role.name;LernGruppe 1};{$targetId}}
[/if]



[#if;{$hasGroup};==;false]
    {responder.text;{user.nickname;{$targetId}} wurde zur Gruppe 1 hinzugefügt.}
    {user.addRole;{role.name;LernGruppe 1};{$targetId}}
[/if]
```

### {responder.ephemeral} 

Die `responder`-Library ermöglicht es Atlas Nachrichten als Antwort auf Befehle zu versenden, die `ephemeral`-Methode sorgt dafür, dass nur der Sender des Befehls die Antwort sehen kann. 

### {if;{user.roles;{$targetId}};includes;{role.id;LernGruppe 1};{=hasGroup;true};{=hasGroup;false}}

1. Die Wenn-Funktion fragt mit Hilfe des `user`-Library und der darin enthaltenen `roles`-methode über die `Discord API` die Rollen des Nutzers ab, der Parameter `$targetId` sagt der Methode hierbei, dass nicht die Rollen des Anwenders, sondern die des Ziels des Befehls abgefragt werden sollen.

2. Der Rückgabewert des API-Calls ist ein Array, in dem die IDs der Rollen als Integer stehen.

3. Die `includes`-Methode vergleicht jetzt den Inhalt des Arrays mit einem weiteren API-Call, welcher von der `id`-Methode aus dem `roles`-Library ausgelöst wird, hierbei wird als Parameter der Klarname der Rolle mitgegeben.

4. Wenn das Array die ID der gefragten Rolle enthält, wird die Variable `hasGroup` auf `true` gesetzt, wenn nicht, wird sie auf `false` gesetzt.


### [#if;{$hasGroup};==;true]

1. Die Wenn-Funktion überprüft, ob der Wert der Variable gleich `true` ist.

2. Wenn dies der Fall ist, wird wieder das `responder`-Library aufgerufen, diesmal wird die `text`-Methode genutzt damit, der Bot eine Nachricht in den Chat sendet, der Inhalt der Nachricht baut sich aus der `nickname`-Methode des ´user`-Labrarys, welche per API-Call mit der ob erklärten `$targetId`-Variable als Parameter, den für den Server gewählten Spitznamen ausgibt und einem String zurück.

3. Als Nächstes wird über die `removeRole`-Methode der API mitgeteilt, dass dem ausgewählten Nutzer eine Rolle entzogen werden soll, die Methode erwartet eine ID in Form eines Int und einen Nutzer, die ID wird über einen weiteren API-Call von der `name`-Methode mit dem Klarnamen der Rolle als Parameter bereitgestellt und der Nutzer wird wie bekannt über die `$targetId`-Variable mitgegeben.

### [#if;{$hasGroup};==;false]

1. Die Funktion macht im Endeffekt das exakte Gegenteil der vorherigen Funktion, nutz hierbei jedoch bis auf einen Unterschied die gleichen Methoden.

2. Anstatt `removeRole` zu nutzen, wird hier `addRole` genutzt, um mit den gleichen Parametern wie vorher dem Nutzer per API-Call eine Rolle zu zuweisen.
