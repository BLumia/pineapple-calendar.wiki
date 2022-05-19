Making a working plasma plasmoid/applet to display Chinese calendar dates is not hard, but since the Chinese calendar system is widely used in mainland China, it could be good to make the feature into KDE.

This page tracks the state of the force to make it into KDE. If you are familiar with Qt and different calendar systems, you can help too!

### Get _alternate calendar system_ support into KDE

Thanks to @easyteacher, the calendar used in KDE will directly support alternate calendar system in Plasma 5.26!

- [x] [BUG-429892 in KDE framework-plasma Bugzilla](https://bugs.kde.org/show_bug.cgi?id=429892)
- [x] [Thread in plasma-devel: Alternate calendar in plasma - feature request discussion](https://mail.kde.org/pipermail/plasma-devel/2020-December/118960.html)
- [x] [Some thought about the correct way to implement the feature](https://docs.google.com/document/d/1iwEwwK9w34ZKOegb8xcecO4u2Pjgv2e7ifXMFKox62Q/edit?usp=sharing)
- [x] [Making calendar decorations reusable between calendar implementations (by kossebau)](https://mail.kde.org/pipermail/kde-pim/2021-November/048137.html)
- [x] [Support sublabel in the calendar events plugin system](https://invent.kde.org/frameworks/kdeclarative/-/issues/1) by [@easyteacher](https://github.com/easyteacher) ([related discussion](https://github.com/BLumia/pineapple-calendar/discussions/7))

### Get the _Chinese calendar system_ support directly from Qt core

- [Thread in Qt development: QCalendar and QCalendarBackend questions](https://lists.qt-project.org/pipermail/development/2020-December/040794.html)
- [QTBUG-89824 in Qt Jira](https://bugreports.qt.io/browse/QTBUG-89824)

---------

If you'd like to help to make it happens, follow the links above, and join the discussion!
