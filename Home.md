■Git、SVN接続用ID、PASSWORD
id：yanagimaiko
pass：9YyrjdJq

■SVN（ドキュメント類）のURL
　→https://ecokaikei.backlog.jp/svn/ECOAP

■Git（プログラムソース）のURL
※環境構築資料でGitのソースを入れる箇所で、下記のURLを使用してください。
・eco.common
　→https://ecokaikei.backlog.jp/git/ECOAP/common.git
・eco.kaikei
　→https://ecokaikei.backlog.jp/git/ECOAP/kaikei.git
・eco.util
　→https://ecokaikei.backlog.jp/git/ECOAP/util.git

■環境構築資料（SVN）
　→ドキュメント類\eco会計\001_開発資料\001_開発環境インストール手順書

■環境構築ドキュメント一覧
・最初に読んでください.txt
・開発環境インストール手順書_0.0.1.docx
　※Eclipseは4.6と記載されておりますが、4.8のほうがよいかもしれません。
　※以下、「手順書①」と記す
・開発環境インストール手順書_0.0.2.docx 
　※以下、「手順書②」と記す
・開発環境インストール手順書_0.0.3（クライアント環境構築補記）.docx 
　※以下、「手順書③」と記す

■手順
１．手順書①の「7.プロジェクトのすべてにチェックを入れて[次へ]ボタンを押下」まで進める 
２．手順書②のp.7「パスの修正」以降を全て進める
３．手順書③の内容を全て進める
４．手順書①に戻り、p.12「Gradleプロジェクトの更新」以降の内容を全て進める

■eco会計ログイン情報
・初期URL（共通ログイン）：
　http://localhost:8081/common/ec001
　※eco会計のログインは別プロジェクトになっています。
　　上記URLからログイン後、eco会計にリダイレクトする仕様です。
・ログインユーザ：
　protec01@kag-holdings.jp
　protec02@kag-holdings.jp
・パスワード：
　qaz12345
https://my.oschina.net/junn/blog/207275

    private int createiLossHoseiKanbai(Sheet sheet, String nengetsu, int col) throws Exception {
		
        Cell lossStartRowCell = getLossStartRowCell(sheet);
        int lossHoseiRowId = lossStartRowCell.getRow().getRowNum();

		String strFormula = "SUM(" + PoiUtil.getCellReferenceStr(DATA_START_COL, DATA_START_COL) + ":"
				+ PoiUtil.getCellReferenceStr(DATA_START_COL, col - 1) + ")";
	    // 四半期表示フラグが１の場合
        if ("1".equals(dateilHeader.getQuarterDispFlg())) {
        	for (i = DATA_START_COL; i < col - 1; i++) {
        		
                // 対象列のタイトル年月を取得
                Cell cellYm = PoiUtil.getCell(sheet, ymStartRow, colIdx);
                String strYm = (String)(PoiUtil.getCellValue(cellYm));
                // 4半期合計(Ｑ)もしくは期合計の場合
                if ("Q".equals(strYm.substring(strYm.length()-1) ) || "期".equals(strYm.substring(strYm.length()-1))) {
        			strSum = strSum - PoiUtil.getCellReferenceStr(lossHoseiRowId, i);
        		}
        		
    		}
        }
    }