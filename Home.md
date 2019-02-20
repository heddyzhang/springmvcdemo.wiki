   private boolean setJyuchuDataForUpd(Sheet sheet, int colIdx, String ankenId, String dataKbn, String syuekiYm,
            List<Map<String, Object>> jyuchuCurrencyList, Map categoryMap) throws Exception {

        boolean isSuccess = true;
        String jyuchuRate;
        String jyuchuSp;
        String jyuchuNet;

		String colTitleMsg = dataKbn == "M" ? syuekiYm : "見込";

        // 受注用の通貨種類情報分を繰り返し
        for (Map<String, Object> jyuchuCurrency : jyuchuCurrencyList) {
            // 通貨コード
            String currencyCode = String.valueOf(jyuchuCurrency.get("CURRENCY_CODE"));
            // 受注レートの通貨名前付けの名称からセールを取得
            Cell cellCurrencyRate = searchCellName(sheet, "JYUCHURATE_" + currencyCode);
            // 受注SPの通貨名前付けの名称からセールを取得
            Cell cellCurrencySP = searchCellName(sheet, "JYUCHUSP_" + currencyCode);

            // セルが取得できない場合、下記の処理を飛ばす
			if (cellCurrencyRate == null || cellCurrencySP == null) {
				continue;
			}

            // 受注レートの行番号を取得
            int rowIdxRate = cellCurrencyRate.getRowIndex();
            // 受注SP金額の行番号を取得
            int rowIdxSP = cellCurrencySP.getRowIndex();

            // 日本円の場合
            if (ConstantString.currencyCodeEn.equals(currencyCode)) {
                // 受注レートが１（固定）
                jyuchuRate = "1";
                // 外貨の場合
            } else {
                // 該当通貨の受注レートを取得
                jyuchuRate = Utils.getObjToStrValue(PoiUtil.getCellValue(PoiUtil.getCell(sheet, rowIdxRate, colIdx)));
            }
            // 受注レートを小数点2桁までを変換し、入力チェックを行う
            String rate = changeAmountStr(jyuchuRate, 2);
            boolean chkRateFlg = chkAmountError(rate, jyuchuRate, rowIdxRate, colTitleMsg);

            // 該当通貨の受注SP金額を取得
            jyuchuSp = Utils.getObjToStrValue(PoiUtil.getCellValue(PoiUtil.getCell(sheet, rowIdxSP, colIdx)));
            // 受注SP金額を小数点2桁まで変換し、入力チェックを行う
            String sp = changeAmountStr(jyuchuSp, 2);
            boolean chkSPFlg = chkAmountError(sp, jyuchuSp, rowIdxSP, colTitleMsg);

            // チェックエラーがないの場合
            if (chkRateFlg && chkSPFlg) {
                // アップロード用の受注ＳＰ情報を作成
                Map<String, Object> jyucyuSpData = new HashMap<>();
                jyucyuSpData.put("ankenId", ankenId);
                jyucyuSpData.put("rirekiId", Integer.parseInt(mikomiUploadBean.getRirekiId()));
                jyucyuSpData.put("dataKbn", dataKbn);
                jyucyuSpData.put("syuekiYm", syuekiYm.replaceAll("/", ""));
                jyucyuSpData.put("currencyCode", currencyCode);
                jyucyuSpData.put("jyuchuRate", Utils.changeBigDecimal(rate));
                jyucyuSpData.put("jyuchuSp", Utils.changeBigDecimal(sp));

                // アップロード用の受注ＳＰリストに追加
                mikomiUploadBean.addJyuchuSpList(jyucyuSpData);
            } else {
                isSuccess = false;
            }
        }

        // 受注NETのＫＥＹ名前付けの名称からセルを取得
        Cell cellJyuchuNet = searchCellName(sheet, "JYUCHUNET_" + "B0000" +"￥" + categoryMap.get("CATEGORY_KBN1")
               + "￥" + categoryMap.get("CATEGORY_KBN2"));
        // セルが取得できない場合、下記の処理を飛ばす
		if (cellJyuchuNet == null) {
			return isSuccess;
		}
        // 受注NETの行番号を取得
        int rowIdxJyuchuNet = cellJyuchuNet.getRowIndex();
        // 受注NET金額を取得
        jyuchuNet = Utils.getObjToStrValue(PoiUtil.getCellValue(PoiUtil.getCell(sheet, rowIdxJyuchuNet, colIdx)));
        // 受注NET金額を整数まで変換し、入力チェックを行う
        String net = changeAmountStr(jyuchuNet);
        boolean chkNetFlg = chkAmountError(net, jyuchuNet, rowIdxJyuchuNet, colTitleMsg);

        // チェックエラーがないの場合
        if (chkNetFlg) {
            // アップロード用の受注Net情報を作成
            Map<String, Object> jyucyuNetData = new HashMap<>();
            jyucyuNetData.put("ankenId", ankenId);
            jyucyuNetData.put("rirekiId", Integer.parseInt(mikomiUploadBean.getRirekiId()));
            jyucyuNetData.put("dataKbn", dataKbn);
            jyucyuNetData.put("syuekiYm", nengetsu.replaceAll("/", ""));
            jyucyuNetData.put("categoryCode", ConstantString.ikkatsuCategoryCode);
            jyucyuNetData.put("categoryKbn1", String.valueOf(categoryMap.get("CATEGORY_KBN1")));
            jyucyuNetData.put("categoryKbn2", String.valueOf(categoryMap.get("CATEGORY_KBN2")));
            jyucyuNetData.put("categoryName1", String.valueOf(categoryMap.get("CATEGORY_NAME1")));
            jyucyuNetData.put("categoryName2", String.valueOf(categoryMap.get("CATEGORY_NAME2")));
            jyucyuNetData.put("jyuchuNet", Utils.changeBigDecimal(net));

            // アップロード用の受注Netに追加
            mikomiUploadBean.addJyuchuNetList(jyucyuNetData);
        } else {
            isSuccess = false;
        }

        return isSuccess;
    }