# お願い
R Studioでプログラムを開いた際に、下記のようなメッセージが出た場合は「Install」をクリックしてください。  
![スクリーンショット 2022-07-12 14 55 51](https://user-images.githubusercontent.com/24307469/178418984-62328bb1-39a0-4d94-b808-601a4cb8cd49.png)

# プログラムのダウンロード
- githubの画面にて「code」のタブをクリックし、「programs」をクリックします。  
![download_pic](https://github.com/nnh/ptosh-csv/wiki/images/Download/ReadMePic01_1.png)  
  
  
- 「Ptosh-csv.R」をクリックします。  
![download_pic](https://github.com/nnh/ptosh-csv/wiki/images/Download/ReadMePic02_1.png)  
  
  
- 「RAW」をクリックします。  
![download_pic](https://github.com/nnh/ptosh-csv/wiki/images/Download/ReadMePic03_1.png)  
  
  
- 「Ctrl」キーと「A」キーを同時に押して全選択状態にし、「Ctrl」キーと「C」キーを同時に押してコピーして下さい。  
![download_pic](https://github.com/nnh/ptosh-csv/wiki/images/Download/ReadMePic04_1.png)  
  
  
- メモ帳などのテキストエディタを開いて、コピーした情報を貼り付け、デスクトップなど、任意の場所に保存して下さい。  
ファイル名は「Ptosh-csv.R」とつけて下さい。  
![download_pic](https://github.com/nnh/ptosh-csv/wiki/images/Download/ReadMePic05_1.PNG)  
  
# プログラムの実行
- 変換する元のCSVファイルを格納します。  
作業用のフォルダを決めたら、そのフォルダの下に「rawdata」という名前のフォルダを作成して下さい。  
※2017/12/1修正バージョン以降、「output」フォルダは作業用のフォルダに自動作成されるようになりました。  
![exce_pic](https://github.com/nnh/ptosh-csv/wiki/images/Exec/ReadMePic00_1.png)  
  
- 「rawdata」の中に、CSVファイルを入れて下さい。団体名で始まるもの、試験名で始まるものすべて同じフォルダに格納します。  
※「団体名_registration_yymmdd_hhmm.csv」「団体名_yymmdd_hhmm.csv」を必ず格納してください。存在しない場合エラーになることがあります。  
（「yymmdd_hhmm」には日付が入ります。）
![exce_pic](https://github.com/nnh/ptosh-csv/wiki/images/Exec/ReadMePic00_2.png)  
  
  
- Rを起動して下さい。  
![exce_pic](https://github.com/nnh/ptosh-csv/wiki/images/Exec/ReadMePic01_1.png)  
  
  
- ファイル→スクリプトを開くを選択し、「Ptosh-csv.R」を開いて下さい。  
![exec_pic](https://github.com/nnh/ptosh-csv/wiki/images/Exec/ReadMePic02_1.png)  
  
  
- 「Ptosh-csv.R」がRエディタで開きます。  
2行目の"JPLSG"を団体名に修正して下さい。  
※〇〇〇_registration_YYMMDD_HHMM.csvの「〇〇〇」の部分  
![exec_pic](https://github.com/nnh/ptosh-csv/wiki/images/Exec/ReadMePic03_2.png)  
3行目の"ALL-B12"を試験名に修正して下さい。  
※◎◎◎_シート名_YYMMDD_HHMM.csvの「◎◎◎」の部分  
![exec_pic](https://github.com/nnh/ptosh-csv/wiki/images/Exec/ReadMePic03_3.png)  
7行目の"//aronas〜"を、先ほどrawdataのフォルダを作成した場所のフォルダパスに変更して下さい。  
![exec_pic](https://github.com/nnh/ptosh-csv/wiki/images/Exec/ReadMePic03_1.png)  
  
  
- 「Ctrl」キーと「A」キーを同時に押して全選択状態にし、右クリックで出る「カーソル行または選択中のRコードを実行」を選択して下さい。  
![download_pic](https://github.com/nnh/ptosh-csv/wiki/images/Exec/ReadMePic04_1.png)  
  
  
- 処理が実行されます。Rコンソールの最後の行に「＞」が表示されたら処理終了です。エラーが出た場合はお手数ですがご連絡下さい。  
![download_pic](https://github.com/nnh/ptosh-csv/wiki/images/Exec/ReadMePic05_1.png)  
  
  
- 作業用フォルダに「output」フォルダが作成され、変換後のファイルが格納されます。  
「rawdata」フォルダに、変換する前のファイル、変換対象外のファイルが残りますので、必要に応じてご確認下さい。  
![download_pic](https://github.com/nnh/ptosh-csv/wiki/images/Exec/ReadMePic06_1.png)  
  
