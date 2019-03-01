getZenrekiChosaItem
getKeikakuSenryoItemList

detailValidateCheck
detailValidateCheck→zenrekiValidateCheck

func_DoNewInput

訂正と検索
Action
detailValidateCheck→search


detailupdate

ＴＯＤＯ　計画線量のチェック



detailValidateCheck

●zenrekiValidateCheck　前歴調査情報の存在チェック
●getKeikakuSenryoItemList　計画線量テーブル存在チェック

●年度ブロック
●番号変換


●内部線量算定結果は[##0.00]の数値フォーマットにしてActionFormにコピー？？？？？


getZenrekiChosaItem
呼び出す場所１：getJikkoSenryoYear(C040Form)

呼び出す場所２：zenrekiValidateCheck(C040Form)



getKeikakuSenryoItemList
呼び出す場所１：detailValidateCheck(C040Form)
呼び出す場所２：getDetailUpdate(C040Form)


func_DoSearch_Result 訂正/削除 or 検索処理時 search 後 callback
選択リストdialog　open
func_doserchdetailfield()


funcSerchCheck




// TODO

public class TKeikakuSenryo {