Java
----

StotinkaOS идва с предварително инсталиран [IcedTea-Web](http://icedtea.classpath.org/wiki/IcedTea-Web), който предлага отворен код Java браузър работещ под Firefox и някои други модерни браузъри, без никакви допълнителни настройки .

---

Adobe Flash player
------

От версия 7.3 Adobe Flash не идва инсталиран по подразбиране, но може да бъде инсталиран от [sos-easy-install](https://github.com/StotinkaOS/Wiki/wiki/sOS-Easy-Install) .

След инсталиране може да промените част от настройките за работа на Flash от меню **Програми -> Разни -> Adobe Flash Player** .

![flash settigns](https://raw.githubusercontent.com/StotinkaOS/Wiki/master/images/flash-settings.png)

- [Storage](http://help.adobe.com/en_US/FlashPlayer/LSM/WS6aa5ec234ff3f285139dc56112e3786b68c-7fff.html) контролира начина, по който уеб сайтовете да използват локално съхранение на оперативна информация.
- [Camera and Mic](http://help.adobe.com/en_US/FlashPlayer/LSM/WS6aa5ec234ff3f285139dc56112e3786b68c-7ff8.html) контролира начина, по който уеб сайтовете могат да използват камерата и микрофона на компютъра.
- [Playback](http://help.adobe.com/en_US/FlashPlayer/LSM/WS6aa5ec234ff3f285139dc56112e3786b68c-7ff5.html) контролира използване на пиъринг мрежа от уеб сайтовете .
- [Advanced](http://help.adobe.com/en_US/FlashPlayer/LSM/WS6aa5ec234ff3f285139dc56112e3786b68c-7ff0.html) контролира как да се обработват данни на браузъра, като обновяване, надеждни местоположения и защитено съдържание.

Freshplayerplugin
-----------------

[Freshplayerplugin](https://github.com/i-rinat/freshplayerplugin) ви позволява да използвате най-актуалната версия на Adobe Flash под Linux .

За да го инсталирате изпълнете в терминала като sudo/root:

```
# yum install freshplayerplugin
```

**Забележкa:** Деинсталирайте пакета `flash-plugin` .