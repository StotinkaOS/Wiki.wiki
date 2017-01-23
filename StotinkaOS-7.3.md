# Описание

Списък на промените в новата версия 7.3 1611 (Algara)

# Основни характеристики

- Извлича се от CentOS 7.3 (1611) .
- GNOME 3.14 десктоп среда.
- Предназначена главно за българските потребители.
- Десктоп фокусирана.
- Конфигурирана така, че дистрибуцията да бъде максимално удобна още като стартирате.
- Лесна за новите потребители, като в същото време и полезна за експерти.
- Софтуер и инструменти от трета страна източници, които не са включени в CentOS.
- Собствено хранилище за пакети (StotinkaOS).
- Графично приложение разработено от екипа за инсталиране на софтуер и настройки на системата - sOS Easy Install .
- Медийни кодеци и DVD поддръжка на възпроизвеждане.
- Rhythmbox 3.3.1 .
- LibreOffice 5 .
- Gimp 2.8.16 .
- Wine 32-битова поддръжка .
- Витуализация и конфигуриране на виртуални машини със помощта на Gnome-boxes .

# Промени спрямо версия 7.2

В сравнение с предишната версия 7.2 следните потребителски функции са се променили в новата версия 7.3 на StotinkaOS.

## Ядро:

- kernel-3.10.0-514

## Нови програми и библиотеки:

#### Графика:

- inkscape (Vector-based drawing program using SVG)

#### Офис:

- fbreader-gtk (E-book reader)
- homebank (Free easy personal accounting for all)

### Звук и видео:

- audacity (Multitrack audio editor with MP3 support)
- simplescreenrecorder (Screen recorder for Linux)
- gnome-sound-recorder (Make simple recordings from your desktop)
- pavucontrol (Volume control for PulseAudio)
- easytag (Tag editor for MP3, Ogg, FLAC and other music files)

### Игри:

- gnome-chess (GNOME Chess game)
- gnome-tetravex (GNOME Tetravex game)

### Интернет:

- uget (Download manager using GTK+ and libcurl)

### Системни:

- gnome-boxes (A simple GNOME 3 application to access remote or virtual systems)
- liveusb-creator (A liveusb creator)

### Помощни:

- alacarte (Menu editor for the GNOME desktop)
- tracker-preferences (Graphical frontend to tracker configuration)
- redshift-gtk (GTK integration for Redshift)

### Включени добавки за Nautilus (файловият мениджър на GNOME)

- deja-dup-nautilus (Déjà Dup extension for nautilus)
- seahorse-nautilus (PGP encryption and signing for nautilus)
- nautilus-image-converter (Nautilus extension to mass resize images)
- easytag-nautilus (Nautilus extension for opening in EasyTAG)

### Драйвери, файлова системата и други полезни инструменти

- argyllcms (ICC compatible color management system)
- tree (File system tree viewer)
- brltty (Braille display driver for Linux/Unix)
- exfat-utils (Utilities for exFAT file system)
- fuse-exfat (Free exFAT file system implementation)
- xfsprogs (Utilities for managing the XFS filesystem)
- system-storage-manager (A single tool to manage your storage)
- sosinfo (Archey-like system information tool for StotinkaOS)
- ddrescue (Fault tolerant "dd" utility for rescuing data from bad media)
- ddrescue (Data recovery tool trying hard to rescue data in case of read errors)

### Речници:

- aspell-bg (Bulgarian dictionaries for Aspell)

### Софтуер за въвеждане на интернационален текст:

- @input-methods

## Нови библиотеки
### Мултимедийни инструменти и кодеци

- x264 (H264/AVC video streams encoder)
- x265 (H.265/HEVC encoder)
- libquicktime (Library for reading and writing Quicktime files)
- libde265 (Open H.265 video codec implementation)
- libmpg123 (MPEG audio Layer 1, 2 and Layer3 library)
- faac (Encoder and encoding library for MPEG2/4 AAC)
- ffmpegthumbnailer (Lightweight video thumbnailer that can be used by file managers)
- mediainfo (Supplies technical and tag information about a video or audio file (CLI))
- mencoder (MPlayer movie encoder)
- gstreamer-plugin-crystalhd (Gstreamer crystalhd decoder plugin)
- gstreamer-plugins-bad-nonfree (Non Free GStreamer streaming media framework "bad" plug-ins)
- gstreamer-plugins-base-tools (tools for GStreamer streaming media framework base plugins)

### Мрежови инструменти:

- NetworkManager-l2tp-gnome (NetworkManager VPN plugin for L2TP and L2TP/IPsec - GNOME files)
- wireless-tools (Wireless ethernet configuration tools)

### Премахнати програми:

- gnome-initial-setup
- gtk-recordmydesktop за сметка на simplescreenrecorder
- grub2-efi-modules
- flash-plugin , пакета ще може да се инсталира допълнително от sos-easy-install
- powertop
- lmsensors
- yum-plugin-priorities
- unetbootin за сметка на liveusb-creator
- sound-juicer

## Хранилища:
### Премахнати

- Хранилището за skype от negativo17 , пакета е вече достъпен от нашето хранилище .
- Хранилището за adobe flash player , flush-plugin пакета ще може да се инсталира от sos-easy-install .
- Хранилището за playonlinux , приложението ще може да се инсталира от sos-easy-install .
- Хранилището за chrome , приложението ще може да се инсталира от sos-easy-install .
- Хранилището за VirtualBox , приложението ще може да се инсталира от sos-easy-install .

## GNOME Десктоп:

- Добавена е по добра интеграция на Qt приложенията под Gnome десктопа с помощта на adwaita-qt .Сега визуалната разлика между Qt и GTK+ приложенията е минимална .
- Gnome shell extensions вече не се тестват за съвместимост с текущата версия на Shell .
- Nautilus (файловият мениджър на GNOME) - е променен да сортира папките преди файловете .

## GNOME Classic сесия

- Дезактивиран е hotcorner .
- AppMenu е премахнато от панела на GNOME, за сметка на това се изобразява в рамките на прозореца на приложението .
- Приложенията добавени като "Любими" се изобразяват директно на панела .
- Премахнати са стрелките от бутоните на панела .
- Известията се изобразяват в десен горен ъгал на екрана .
- Ускорена е скороста на анимация на шела .

## Изчистени грешки/Bugs

- Оправена е грешка при инсталиране в UEFI режим .
- Оправена е грешка с Wine и стартирането на 32-битови приложения (#thread-453-post-4494) .
- https://wiki.centos.org/Manuals/ReleaseNotes/CentOS7#head-0cbcb48e7d627c216c98ed032b24bd6ef494f56c

## Известни грешки/Bugs

- https://wiki.centos.org/Manuals/ReleaseNotes/CentOS7#head-281c090cc4fbc6bb5c7d4cd82a266fce807eee7c

## Подробна документация
### CentOS-7.3ReleaseNotes
- https://wiki.centos.org/Manuals/ReleaseNotes/CentOS7

### RHEL-7.3ReleaseNotes
- https://access.redhat.com/documentation/en-US/Red_Hat_Enterprise_Linux/7/html/7.3_Release_Notes/