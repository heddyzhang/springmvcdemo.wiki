setJyuchuCurrencyCode                
// 通貨コードをセット
                cell = PoiUtil.getCell(sheet, wkRow, 3);
                PoiUtil.setCellValue(cell, currencyCode);
                // TODO 該当CELLの名称を設定（upload用）
                PoiUtil.setCellName(sheet, "_" + currencyCode, wkRow, 3 );    

public void setJyuchuDataByYm(Sheet sheet, Map<String, Object> paramMap, int colIdx) {

    	 int rowSpRateIdx;
    	 int rowSpKingakuIdx;
    	 int spTotalCell = 0;
    	 String totalSpFormula;
    	 
    	 // 受注SP情報を取得
    	 Map<String, Object> jyuchuSpData = downloadFacade.selectKnSogenkaTsuki(paramMap);
    	 
    	 for(int idx=0; idx < jyuchuCurrencyList.size(); idx++) {

             // 受注レート行番号を取得
    		 rowSpRateIdx = headStartMap.get("jyuchuSpRate") + idx;
             // 受注レートの内容を設定
             PoiUtil.setCellValue(sheet, rowIdx, colIdx, jyuchuSpData.get("RATE"));


             // 受注SP行番号を取得
             rowSpKingakuIdx = headStartMap.get("jyuchuSpKingaku") + idx + currencyList.size();
             // 受注SP行の内容を設定
             PoiUtil.setCellValue(sheet, rowIdx, colIdx, jyuchuSpData.get("SP"));

             // 最初の何番目の場合
             if (idx = 0) {
            	 // 受注レート * 受注SP
            	 totalSpFormula = PoiUtil.getCellReferenceStr(rowSpRateIdx, col) + "*" 
            			 + PoiUtil.getCellReferenceStr(rowSpRateIdx, col);
             // その以降の場合
             } else {
            	 totalSpformula = totalSpFormula + "+" + PoiUtil.getCellReferenceStr(rowSpRateIdx, col) + "*" 
            			 + PoiUtil.getCellReferenceStr(rowSpRateIdx, col);
             }    
    	 }
    	 
    	 rowSpTotalIdx = headStartMap.get("jyuchuSpKingaku") + currencyList.size();
         // 合計セールを取得
         cell = PoiUtil.getCell(sheet, headStartMap.get("jyuchuSpKingaku") + currencyList.size(), col);
         // 合計公式を設定
         cell.setCellFormula("ROUND(" + totalSpformula + ",2");

    }