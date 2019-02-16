
 private final int JYUCHU_FSTYLE_COL = 8;
private final int JYUCHU_HSTYLE_COL = 9;
setDitailDataの中            

// 最終見込の出力列
startColWithJyuchuFH = col + 1;


setMoneyData
        // 受注SP情報リストを取得
        List<Map<String, Object>> jyuchuSpMapList = downloadFacade.selectJyuchuSpMapList(paramMap);
        // 受注NET情報を取得
        Map<String, Object> jyuchuNetMap = downloadFacade.selectJyuchuNetMap(paramMap);
        // 受注情報を設定
        setJyuchuData(sheet, col, jyuchuSpMapList, jyuchuNetMap);



    /**
     * 最終見込列と最終見込む列を作成
     */
    private void setJyuchuDataWithFH() {

    	/*
    	 * 最終見込む列を作成
    	 * スタイルシートをcopy
    	 */
    	PoiUtil.copyColumnStyleValue(sheet, startColWithFH, styleSheet, JYUCHU_FSTYLE_COL , ymStartRow, 0);

    	// 最終見込列の検索区分
        paramMap.put("dataKbn", dataKbn);
        // 受注SP情報リストを取得
        List<Map<String, Object>> jyuchuSpMapList = downloadFacade.selectJyuchuSpMapList(paramMap);
        // 受注NET情報を取得
        Map<String, Object> jyuchuNetMap = downloadFacade.selectJyuchuNetMap(paramMap);
        // 受注情報を設定
        setJyuchuData(sheet, col, jyuchuSpMapList, jyuchuNetMap);

    	/*
    	 * 最終見込む列を作成
    	 * スタイルシートをcopy
    	 */
    	PoiUtil.copyColumnStyleValue(sheet, startColWithFH + 1, styleSheet, JYUCHU_HSTYLE_COL ,0);
    	// 最終見込列の検索区分
        paramMap.put("dataKbn", dataKbn);
        // 受注SP情報リストを取得
        List<Map<String, Object>> jyuchuSpMapList = downloadFacade.selectJyuchuSpMapList(paramMap);
        // 受注NET情報を取得
        Map<String, Object> jyuchuNetMap = downloadFacade.selectJyuchuNetMap(paramMap);
        // 受注情報を設定
        setJyuchuData(sheet, col, jyuchuSpMapList, jyuchuNetMap);
    }

        // 受注SPの四半期データをセット
        for(int idx=0; idx < jyuchuSpDataList.size(); idx++) {
            // TODO 受注SP行番号を取得
            row = headStartMap.get("uriKonkai") + idx;
            cell = PoiUtil.getCell(sheet, row, col);

            // 四半期の場合
            if (kbn == 0) {
            	// SUM(過去３ヶ月の受注SP)をセット
                cell.setCellFormula( getQuarterCellFormula(row, startColQ, endColQ) );
            // 期の場合
            } else if (kbn == 1) {
            	// SUM(過去６ヶ月の受注SP)をセット
                cell.setCellFormula( getKiCellFormula(row) );
            }
        }
        // 受注SP合計行の四半期データをセット
        // 受注NETの四半期データをセット



   /**
     * 受注情報によって、内容と計算式を設定
     * @param sheet
     * @param paramMap
     * @param colIdx
     */
    public void setJyuchuData(Sheet sheet, int colIdx,  List<Map<String, Object>> jyuchuSpMapList,
    		Map<String, Object> jyuchuNetMap) throws Exception {

        int rowSpRateIdx = 0;
        int rowSpKingakuIdx = 0;
        int rowNetIdx = 0;
        Cell spTotalCell;
        String totalSpFormula = "";
        String rateCellRef;
        Cell cell;

        // 検索した受注情報SPを繰り返し
        for (int idx = 0; idx < jyuchuSpMapList.size(); idx++) {

            // 受注SP情報
            Map<String, Object> jyuchuSpMap = jyuchuSpMapList.get(idx);
            // 受注レート行番号を取得
            rowSpRateIdx = (int) headStartMap.get("jyuchuSpRateStartRow") + idx;
            // 受注レート行の内容を設定
            PoiUtil.setCellValue(sheet, rowSpRateIdx, colIdx, jyuchuSpMap.get("JYUCHU_RATE"));

            // 受注SP行番号を取得
            rowSpKingakuIdx = (int) headStartMap.get("jyuchuSpKingakuStartRow") + idx;
            // 受注SP行の内容を設定
            PoiUtil.setCellValue(sheet, rowSpKingakuIdx, colIdx, jyuchuSpMap.get("JYUCHU_SP"));

            // 日本円の場合、受注レートが1を設定
            rateCellRef = ConstantString.currencyCodeEn.equals(jyuchuSpMap.get("CURRENCY_CODE"))
            		? "1" : PoiUtil.getCellReferenceStr(rowSpRateIdx, colIdx);


            // 最初の1番目の場合
            if (idx == 0) {
                // SUM(受注SP) * SUM(受注レート)
                totalSpFormula = "SUM(" + PoiUtil.getCellReferenceStr(rowSpKingakuIdx, colIdx)
                	+ ") * SUM(" + rateCellRef + ")";
            // その以降の場合
            } else {
                // SUM(受注SP1) * SUM(受注レート1), SUM(受注SP2) * SUM(受注レート2),...
                totalSpFormula = totalSpFormula + ",SUM(" + PoiUtil.getCellReferenceStr(rowSpKingakuIdx, colIdx)
                	+ ") * SUM(" + rateCellRef + ")";
            }
        }

        // 受注SP合計のセールを取得
        spTotalCell = PoiUtil.getCell(sheet, (int) headStartMap.get("jyuchuSpKingakuStartRow") + jyuchuSpMapList.size(), colIdx);
        // 計算公式を設定
        spTotalCell.setCellFormula("ROUND(SUM(" + totalSpFormula + "), 2)");

        // TODO 受注NET行番号を取得
        rowNetIdx = (int) headStartMap.get("jyuchuNetStartRow");
        // 受注NET行の内容を設定
        PoiUtil.setCellValue(sheet, rowNetIdx, colIdx, jyuchuNetMap.get("JYUCHU_RATE"));

    }



