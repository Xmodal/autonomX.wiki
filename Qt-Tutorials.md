## QML and C++

This page lists a few tutorials that could be useful for Qt developers to work with Qt in C++ and QML.

Un tutoriel à étudier: https://www.youtube.com/watch?v=9BcAYDlpuT8 - car je crois qu'on risque de vouloir utiliser des modèles C++ depuis QML, pour ce projet. Une autre option (plus facile) et de faire des modèles en QML, mais si on veut que les algorithmes roulent en C++, pour être plus rapides, on voudra probablement plutôt des modèles en C++.

Plus facile, voici les modèles en QML: https://www.youtube.com/watch?v=F1uPn16ygHQ

Voici un tutorial de QtQuick Controls 2, le GUI toolkit que je recommande. (c'est en QML - soit une sorte de JavaScript que l'on peut agencer avec du C++ dans Qt) https://doc.qt.io/archives/qt-5.11/qtquickcontrols2-chattutorial-example.html

https://doc.qt.io/archives/qt-5.11/qabstractlistmodel.html

Here is a tutorial about creating custom QML types from C++: https://doc.qt.io/qt-5/qtqml-cppintegration-definetypes.html

Côté C++, peut-être lire la page sur les threads, aussi: https://doc.qt.io/qt-5/thread-basics.html

Here is a good free PDF about Qt: https://qmlbook.github.io/

## State saving

Pour la sauvegarde des données, peut-être que LocalStorage serait bien, ou JSON: https://doc.qt.io/qt-5/topics-data-storage.html

## Internationalization

To make the text multilingual, use qsTr().
