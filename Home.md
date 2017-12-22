### Intel IDEA で実行可能な jar を作る方法

参考 URL
https://qiita.com/nwtgck/items/7a61c5bb9d5b2d266cfe

① product structure -> Artifacts -> add[+] From modules with dependencies.. -> Main class 指定, ok 

② Build -> Build Artifacts.. -> Build

③出来上がったら、/out/artifacs/nnnn_jar/ 直下の jarを
java -jar nnnn.jar で実行する

④ AppMaker　などで app化