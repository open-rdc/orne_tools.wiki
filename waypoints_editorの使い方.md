# waypoints_editor立ち上\げ
* rviz上で編集
```
$ roslaunch orne_waypoints_editor edit_waypoints_viz.launch
```
* joystickでorneを動かしつつwaypointsを設置 + rviz上で編集
```
$ roslaunch orne_waypoints_editor edit_waypoints_joy.launch
```
* 特定のwaypointsのyamlファイルを指定して編集
```
roslaunch orne_waypoints_editor edit_waypoints_(vizまたはjoy).launch waypoints_file:=(フルパスでwaypointsのyamlファイルを指定)
```
* 特定のmapを指定してwaypoints編集
```
roslaunch orne_waypoints_editor edit_waypoints_(vizまたはjoy).launch map_file:=(フルパスでmapのyamlファイルを指定)
```
# 操作方法
* waypoint or goalの移動
    * 編集したいwaypoint or goalをクリックしながら移動
* waypointの追加
    * 左上の"publish point"をクリック→waypointを設置したい場所をクリック

    ![w](https://github.com/open-rdc/orne_tools/wiki/img/Screenshot\ from\ 2016-05-23\ 15\:42\:45.png)
* goalの設置
    * 左上の"2d nav goal"をクリック→goalを設置したい場所をクリック

    ![g](https://github.com/open-rdc/orne_tools/wiki/img/Screenshot\ from\ 2016-05-23\ 15\:43\:19.png)
* waypoint or goalの削除
    * 編集したいwaypoint or goalを右クリック→"delete"をクリック

    ![dlete](https://github.com/open-rdc/orne_tools/wiki/img/Screenshot\ from\ 2016-05-23\ 15\:40\:57.png)
* waypointの挿入
    * 編集したいwaypointを右クリック→"insert"にカーソルを合わせる
        * クリックしたwaypointの前に挿入する場合："prev"をクリック

        ![prev](https://github.com/open-rdc/orne_tools/wiki/img/Screenshot\ from\ 2016-05-23\ 15\:41\:51.png)
        * クリックしたwaypointの後に挿入する場合: "next"をクリック

        ![next](https://github.com/open-rdc/orne_tools/wiki/img/Screenshot\ from\ 2016-05-23\ 15\:42\:10.png)
* waypointsの保存
    * 左下の"savewaypoints"をクリック
    
    ![save](https://github.com/open-rdc/orne_tools/wiki/img/Screenshot\ from\ 2016-05-23\ 15\:43\:39.png)
