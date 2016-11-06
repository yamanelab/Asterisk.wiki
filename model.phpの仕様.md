model.phpにはModelクラスが実装してある。
Modelクラスの詳細は以下の通り。

## メソッド

* getMemberList() : Array  
メンバーIDのリストを返す

* getMemberDetail($id) : Member  
メンバーIDに対応する詳細情報を返す(Memberクラスが別途定義されている)

* updateMember($id, $member) : void  
メンバーID($id)の詳細情報を$memberで更新する

* addMember($id, $member) : void  
メンバーID($id)で$memberを追加する

* removeMember($id) : void  
メンバーID($id)を削除する

## メモ

* ファイルはJSON形式でJSON_PATH(="member_data.json")に保存されている
* データの修正の度にデータ更新をしている