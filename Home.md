    /**
     * 計算した粗利とM率の結果を設定
     * @param jyuchuTotalData
     * @param jyuchuNetData
     */
    private void setArariMrateByCalc(KiJyuchuTotalData jyuchuTotalData, KiJyuchuNetData jyuchuNetData) {

        String[] colFooterAry = {"BRuikei", "1", "2", "3", "4", "5", "6", "7", "8", "9", "10", "11", "12", "K1", "K2", "G", "1Q", "2Q", "3Q", "4Q",
                "K1Diff", "K2Diff", "GDiff", "1QDiff", "2QDiff", "3QDiff", "4QDiff", "Tm", "F", "H"};

        // 計算した粗利とM率の結果を画面表示用のMapに変換
        HashMap<String, String> jyuchuArariMap = new HashMap<>();
        HashMap<String, String> jyuchuMRateMap = new HashMap<>();
    	for (String colFooter : colFooterAry) {
            // 受注管理情報(SP)の合計情報の各列を取得
            Object sp = PropertyUtils.getProperty(jyuchuTotalData, "jyuchu" + colFooter);
            BigDecimal bigSp = (sp != null ? (BigDecimal) sp : null);
            // 受注管理情報(NET)の合計情報の各列を取得
            Object net = PropertyUtils.getProperty(jyuchuNetData, "jyuchu" + colFooter);
            BigDecimal bigNet = (net != null ? (BigDecimal) net : null);

            String arari = null;
            String mrate = null;
            // 受注管理情報(NET)が空白以外の場合
            if (bigNet != null) {
                // 粗利を計算
                arari = syuuekiUtils.exeFormatUnit(syuuekiUtils.switchingCurrencyUnit(syuuekiUtils.arari(bigSp, bigNet), s004Bean.getJpyUnit()));
                // M率を計算
                mrate = syuuekiUtils.mrate(bigSp, bigNet);
            }

            jyuchuArariMap.put("jyuchu" + colFooter, arari);
            jyuchuMRateMap.put("jyuchu" + colFooter, mrate);
        }

    }
