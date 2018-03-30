CREATE OR REPLACE PACKAGE BODY APPS.P_DOWNLOAD
/********************************************************************************/
/*    システム名：保守リストシステム                                            */
/*  パッケージID：P_DOWNLOAD                                                    */
/*  対象サービス：管理番号紐付登録処理                                          */
/*      機能説明：                                                              */
/*    バージョン：1.0.0                                                         */
/*        作成日：2016/10/04                                                    */
/*        作成者：KAMIMURA@NPC                                                  */
/*    最終更新日：                                                              */
/*    最終更新者：                                                              */
/*                                                                              */
/*  COPYRIGHT(C)2016 TOSHIBA I.S. CORPORATION,ALL RIGHTS RESERVED.              */
/********************************************************************************/
IS
type DOWNLOAD_TYPE is table of CSS_T_DOWNLOAD_INFO%rowtype INDEX BY BINARY_INTEGER;

    /********************************************************************************/
    -- 定数定義
    /********************************************************************************/
    -- リターンコード
    C_STS_NORMAL    CONSTANT NUMBER       DEFAULT 0;
    C_STS_WARNING   CONSTANT NUMBER       DEFAULT 1;
    C_STS_ERROR     CONSTANT NUMBER       DEFAULT 9;
    C_PACKAGE_ID    CONSTANT VARCHAR2(50) DEFAULT 'P_DOWNLOAD';

    C_BUIL_KBN_TELC CONSTANT VARCHAR2(10) DEFAULT '01';
    C_BUIL_KBN_TCC  CONSTANT VARCHAR2(10) DEFAULT '02';

    -- 2017/03/23 Add
--2017/08/17 Del<S>
--    C_CMD_CODE_ELEVATOR        CONSTANT VARCHAR2(10) DEFAULT '01';
--    C_CMD_CODE_AIR_CON         CONSTANT VARCHAR2(10) DEFAULT '02';
--    C_CMD_CODE_POWER_SUPPLY    CONSTANT VARCHAR2(10) DEFAULT '03';
--    C_CMD_CODE_ILLUMINATION    CONSTANT VARCHAR2(10) DEFAULT '04';
--    C_CMD_CODE_OTHER           CONSTANT VARCHAR2(10) DEFAULT '05';
--2017/08/17 Del<E>
    C_SYS_USERID    CONSTANT VARCHAR2(10) DEFAULT 'SYSTEM';    -- システム連動 更新者

    /********************************************************************************/
    -- 変数定義
    /********************************************************************************/
    -- セット値
    P_SYSDATE     DATE         DEFAULT SYSDATE;
    P_USERID      VARCHAR2(10) DEFAULT 'BATCH';
    -- 処理件数カウント
    P_DATA_CNT    NUMBER       DEFAULT 0;

    /********************************************************************************/
    -- (TCC)MJ数、製品区分、出荷年月（出荷年＋出荷月）
    /********************************************************************************/
    PROCEDURE PROC_DOWNLOAD_TCC(
        OUT_ERRBUF      OUT VARCHAR2,  -- エラーメッセージ
        OUT_RETCODE     OUT NUMBER,    -- リターンコード（0:正常 1:警告 9:異常）
        P_DOWNLOAD      OUT CSS_T_DOWNLOAD_INFO%ROWTYPE,
        B_ID            IN  CSS_T_BUILDING.BDG_BUILDING_ID%TYPE
    )
    IS
        /********************************************************************************/
        -- 定数定義
        /********************************************************************************/
        C_PROGRAM_ID    CONSTANT VARCHAR2(100) DEFAULT 'PROC_DOWNLOAD_TCC';

    BEGIN
        --変数初期化
        OUT_ERRBUF  := NULL;            -- エラーメッセージ
        OUT_RETCODE := C_STS_NORMAL;    -- リターンコード（0:正常 1:警告 2:異常）

        SELECT CMD_BUILDING_ID
              , LISTAGG(CMD_FLOOR_SCALE,',') WITHIN GROUP (ORDER BY CMD_BUILDING_ID) CMD_FLOOR_SCALE
              , LISTAGG(CMD_PRODUCT_KBN,',') WITHIN GROUP (ORDER BY CMD_BUILDING_ID) CMD_PRODUCT_KBN
              , LISTAGG(CMD_SHIPPING_DATE,',') WITHIN GROUP (ORDER BY CMD_BUILDING_ID) CMD_SHIPPING_DATE
              , LISTAGG(CMD_ATTRIBUTE1,',') WITHIN GROUP (ORDER BY CMD_BUILDING_ID) CMD_ATTRIBUTE1
         INTO P_DOWNLOAD.DOI_BUILDING_ID,
              P_DOWNLOAD.DOI_FLOOR_SCALE,
              P_DOWNLOAD.DOI_PRODUCT_KBN,
              P_DOWNLOAD.DOI_SHIPPING_DATE,
              P_DOWNLOAD.DOI_HP
          FROM(
            SELECT CMD_BUILDING_ID
                  ,CMD_FLOOR_SCALE
                  ,CMD_PRODUCT_KBN
                  ,CMD_SHIPPING_DATE
                  ,CMD_ATTRIBUTE1
                 FROM CSS_T_COMMODITY
                -- GROUP BY CMD_BUILDING_ID
            WHERE CMD_BUILDING_ID = B_ID
          )
        GROUP BY CMD_BUILDING_ID;

    EXCEPTION
        /************************************************************************************************************************/
        /* 例外処理                                                                                                             */
        /************************************************************************************************************************/
        -- データが見つからない場合の処理
        WHEN NO_DATA_FOUND
        THEN
            P_DOWNLOAD.DOI_BUILDING_ID := B_ID;

        WHEN OTHERS
        THEN
            -- トランザクションの取消
            ROLLBACK;
            -- 出力引数のセット
            OUT_RETCODE := C_STS_ERROR;
            OUT_ERRBUF  := C_PACKAGE_ID || '.' || C_PROGRAM_ID || ':'||SQLERRM;

    END PROC_DOWNLOAD_TCC;

    /********************************************************************************/
    -- (TELC)エレベータ台数、エスカレータ台数、FS開始年月（FS開始年月日の一番古い値）
    -- 2017/03/23 Add (TELC)管理番号、延床、フロア数を追加
    /********************************************************************************/
    PROCEDURE PROC_DOWNLOAD_TELC (
        OUT_ERRBUF      OUT VARCHAR2,  -- エラーメッセージ
        OUT_RETCODE     OUT NUMBER,    -- リターンコード（0:正常 1:警告 9:異常）
        P_DOWNLOAD      OUT CSS_T_DOWNLOAD_INFO%ROWTYPE,
        B_ID            IN  CSS_T_BUILDING.BDG_BUILDING_ID%TYPE
    )
    IS
        /********************************************************************************/
        -- 定数定義
        /********************************************************************************/
        C_PROGRAM_ID    CONSTANT VARCHAR2(100) DEFAULT 'PROC_DOWNLOAD_TELC';

        /********************************************************************************/
        -- 変数定義
        /********************************************************************************/
        P_REP        VARCHAR2(100);

    BEGIN
        --変数初期化
        OUT_ERRBUF  := NULL;            -- エラーメッセージ
        OUT_RETCODE := C_STS_NORMAL;    -- リターンコード（0:正常 1:警告 2:異常）

        SELECT CMD_BUILDING_ID
              , LISTAGG(ELEVATOR,',') WITHIN GROUP (ORDER BY CMD_BUILDING_ID) ELEVATOR
              , LISTAGG(ESCALATOR,',') WITHIN GROUP (ORDER BY CMD_BUILDING_ID) ESCALATOR
              --, LISTAGG(BDI_COMPLETION_DATE,',') WITHIN GROUP (ORDER BY CMD_BUILDING_ID) BDI_COMPLETION_DATE
              , MIN(TO_CHAR(BDI_COMPLETION_DATE,'RR-MM-DD')) BDI_COMPLETION_DATE
              -- 2017/03/23 Add (TELC)管理番号、延床、フロア数 を追加
              , LISTAGG(CMD_CONTROL_NUMBER, ',')  WITHIN GROUP (ORDER BY CMD_BUILDING_ID) CMD_CONTROL_NUMBER
              , LISTAGG(CMD_TOTAL_FLOOR_SPACE, ',')  WITHIN GROUP (ORDER BY CMD_BUILDING_ID) CMD_TOTAL_FLOOR_SPACE
              , LISTAGG(CMD_FLOOR_SCALE, ',')  WITHIN GROUP (ORDER BY CMD_BUILDING_ID) CMD_FLOOR_SCALE
         INTO P_DOWNLOAD.DOI_BUILDING_ID,
              P_DOWNLOAD.DOI_ELEVATOR,
              P_DOWNLOAD.DOI_ESCALATOR,
              P_DOWNLOAD.DOI_COMPLETION_DATE,
              -- 2017/03/23 Add (TELC)管理番号、延床、フロア数 を追加
              P_DOWNLOAD.DOI_CONTROL_NUMBER,
              P_DOWNLOAD.DOI_TOTAL_FLOOR_SPACE,
              P_DOWNLOAD.DOI_FLOOR_SCALE2
          FROM(
            SELECT CMD_BUILDING_ID
                  ,DECODE(INSTR(CMD_SPECIFICATIONS, 'エスカレータ', 1),0,CMD_SPECIFICATIONS,NULL) AS ELEVATOR
                  ,DECODE(INSTR(CMD_SPECIFICATIONS, 'エスカレータ', 1),0,NULL,CMD_SPECIFICATIONS) AS ESCALATOR
                  ,(SELECT BDI_COMPLETION_DATE FROM CSS_T_BUILDING_INFO WHERE BDI_BUILDING_ID = B_ID) AS BDI_COMPLETION_DATE
                  -- 2017/03/23 Add (TELC)管理番号、延床、フロア数 を追加
                  ,CMD_CONTROL_NUMBER
                  ,CMD_TOTAL_FLOOR_SPACE
                  ,CMD_FLOOR_SCALE
              FROM CSS_T_COMMODITY
                -- GROUP BY CMD_BUILDING_ID
             WHERE CMD_BUILDING_ID = B_ID
          )
        GROUP BY CMD_BUILDING_ID;

    EXCEPTION
        /************************************************************************************************************************/
        /* 例外処理                                                                                                             */
        /************************************************************************************************************************/
        -- データが見つからない場合の処理
        WHEN NO_DATA_FOUND
        THEN
            P_DOWNLOAD.DOI_BUILDING_ID := B_ID;

        WHEN OTHERS
        THEN
            -- トランザクションの取消
            ROLLBACK;
            -- 出力引数のセット
            OUT_RETCODE := C_STS_ERROR;
            OUT_ERRBUF  := C_PACKAGE_ID || '.' || C_PROGRAM_ID || ':'||SQLERRM;

    END PROC_DOWNLOAD_TELC;

    /********************************************************************************/
    -- ＴＤＳの商材情報
    /********************************************************************************/
    PROCEDURE PROC_TDS (
        OUT_ERRBUF      OUT VARCHAR2,  -- エラーメッセージ
        OUT_RETCODE     OUT NUMBER,    -- リターンコード（0:正常 1:警告 9:異常）
        P_DOWNLOAD      OUT CSS_T_DOWNLOAD_INFO%ROWTYPE,
        B_ID            IN  CSS_T_BUILDING.BDG_BUILDING_ID%TYPE
    )
    IS
        /********************************************************************************/
        -- 定数定義
        /********************************************************************************/
        C_PROGRAM_ID    CONSTANT VARCHAR2(100) DEFAULT 'PROC_TDS';

    BEGIN
        --変数初期化
        OUT_ERRBUF  := NULL;            -- エラーメッセージ
        OUT_RETCODE := C_STS_NORMAL;    -- リターンコード（0:正常 1:警告 2:異常）

-- 2017/05/02 Chg(S) (NPC)yanagi 商材詳細複数件対応
--        SELECT (SELECT CMD_NAME FROM CSS_M_CONTACT_TYPE WHERE CMD_CODE = PCD_EXHIGH_VOLTAGE) AS PCD_EXHIGH_VOLTAGE
--              ,(SELECT CMD_NAME FROM CSS_M_CONTACT_TYPE WHERE CMD_CODE = PCD_HIGH_PRESSURE) AS PCD_HIGH_PRESSURE
--              ,(SELECT CMD_NAME FROM CSS_M_CONTACT_TYPE WHERE CMD_CODE = PCD_LOW_PRESSURE) AS PCD_LOW_PRESSURE
--              ,(SELECT CMD_NAME FROM CSS_M_CONTACT_TYPE WHERE CMD_CODE = PCD_MOTOR) AS PCD_MOTOR
--              ,(SELECT CMD_NAME FROM CSS_M_CONTACT_TYPE WHERE CMD_CODE = PCD_PRIVATE_POWER_GENERATION) AS PCD_PRIVATE_POWER_GENERATION
--              ,(SELECT CMD_NAME FROM CSS_M_CONTACT_TYPE WHERE CMD_CODE = PCD_CENTRAL_MONITORING) AS PCD_INSTRUMENTATION
--              ,(SELECT CMD_NAME FROM CSS_M_CONTACT_TYPE WHERE CMD_CODE = PCD_INSTRUMENTATION) AS PCD_INSTRUMENTATION
--              ,(SELECT CMD_NAME FROM CSS_M_CONTACT_TYPE WHERE CMD_CODE = PCD_TELEMETRY) AS PCD_TELEMETRY
--              ,(SELECT CMD_NAME FROM CSS_M_CONTACT_TYPE WHERE CMD_CODE = PCD_WATER_QUALITY_METER) AS PCD_WATER_QUALITY_METER
--              ,(SELECT CMD_NAME FROM CSS_M_CONTACT_TYPE WHERE CMD_CODE = PCD_LIFT_ROPEWAY) AS PCD_LIFT_ROPEWAY
--              ,(SELECT CMD_NAME FROM CSS_M_CONTACT_TYPE WHERE CMD_CODE = PCD_SLUDGE_DRYING_MACHINE) AS PCD_SLUDGE_DRYING_MACHINE
--              ,(SELECT CMD_NAME FROM CSS_M_CONTACT_TYPE WHERE CMD_CODE = PCD_SOLAR_POWER) AS PCD_SOLAR_POWER
--              ,(SELECT CMD_NAME FROM CSS_M_CONTACT_TYPE WHERE CMD_CODE = PCD_PV_PCS) AS PCD_PV_PCS
--              ,(SELECT CMD_NAME FROM CSS_M_CONTACT_TYPE WHERE CMD_CODE = PCD_UPS) AS PCD_UPS
--              ,(SELECT CMD_NAME FROM CSS_M_CONTACT_TYPE WHERE CMD_CODE = PCD_DRIVE) AS PCD_DRIVE
--              ,(SELECT CMD_NAME FROM CSS_M_CONTACT_TYPE WHERE CMD_CODE = PCD_OTHER) AS PCD_OTHER
        SELECT LISTAGG((SELECT CMD_NAME FROM CSS_M_CONTACT_TYPE WHERE CMD_CODE = PCD_EXHIGH_VOLTAGE),',') WITHIN GROUP (ORDER BY PCD_BUILDING_ID, PCD_COMMODITY_SEQ) AS PCD_EXHIGH_VOLTAGE
              ,LISTAGG((SELECT CMD_NAME FROM CSS_M_CONTACT_TYPE WHERE CMD_CODE = PCD_HIGH_PRESSURE),',') WITHIN GROUP (ORDER BY PCD_BUILDING_ID, PCD_COMMODITY_SEQ) AS PCD_HIGH_PRESSURE
              ,LISTAGG((SELECT CMD_NAME FROM CSS_M_CONTACT_TYPE WHERE CMD_CODE = PCD_LOW_PRESSURE),',') WITHIN GROUP (ORDER BY PCD_BUILDING_ID, PCD_COMMODITY_SEQ) AS PCD_LOW_PRESSURE
              ,LISTAGG((SELECT CMD_NAME FROM CSS_M_CONTACT_TYPE WHERE CMD_CODE = PCD_MOTOR),',') WITHIN GROUP (ORDER BY PCD_BUILDING_ID, PCD_COMMODITY_SEQ) AS PCD_MOTOR
              ,LISTAGG((SELECT CMD_NAME FROM CSS_M_CONTACT_TYPE WHERE CMD_CODE = PCD_PRIVATE_POWER_GENERATION),',') WITHIN GROUP (ORDER BY PCD_BUILDING_ID, PCD_COMMODITY_SEQ) AS PCD_PRIVATE_POWER_GENERATION
              ,LISTAGG((SELECT CMD_NAME FROM CSS_M_CONTACT_TYPE WHERE CMD_CODE = PCD_CENTRAL_MONITORING),',') WITHIN GROUP (ORDER BY PCD_BUILDING_ID, PCD_COMMODITY_SEQ) AS PCD_INSTRUMENTATION
              ,LISTAGG((SELECT CMD_NAME FROM CSS_M_CONTACT_TYPE WHERE CMD_CODE = PCD_INSTRUMENTATION),',') WITHIN GROUP (ORDER BY PCD_BUILDING_ID, PCD_COMMODITY_SEQ) AS PCD_INSTRUMENTATION
              ,LISTAGG((SELECT CMD_NAME FROM CSS_M_CONTACT_TYPE WHERE CMD_CODE = PCD_TELEMETRY),',') WITHIN GROUP (ORDER BY PCD_BUILDING_ID, PCD_COMMODITY_SEQ) AS PCD_TELEMETRY
              ,LISTAGG((SELECT CMD_NAME FROM CSS_M_CONTACT_TYPE WHERE CMD_CODE = PCD_WATER_QUALITY_METER),',') WITHIN GROUP (ORDER BY PCD_BUILDING_ID, PCD_COMMODITY_SEQ) AS PCD_WATER_QUALITY_METER
              ,LISTAGG((SELECT CMD_NAME FROM CSS_M_CONTACT_TYPE WHERE CMD_CODE = PCD_LIFT_ROPEWAY),',') WITHIN GROUP (ORDER BY PCD_BUILDING_ID, PCD_COMMODITY_SEQ) AS PCD_LIFT_ROPEWAY
              ,LISTAGG((SELECT CMD_NAME FROM CSS_M_CONTACT_TYPE WHERE CMD_CODE = PCD_SLUDGE_DRYING_MACHINE),',') WITHIN GROUP (ORDER BY PCD_BUILDING_ID, PCD_COMMODITY_SEQ) AS PCD_SLUDGE_DRYING_MACHINE
              ,LISTAGG((SELECT CMD_NAME FROM CSS_M_CONTACT_TYPE WHERE CMD_CODE = PCD_SOLAR_POWER),',') WITHIN GROUP (ORDER BY PCD_BUILDING_ID, PCD_COMMODITY_SEQ) AS PCD_SOLAR_POWER
              ,LISTAGG((SELECT CMD_NAME FROM CSS_M_CONTACT_TYPE WHERE CMD_CODE = PCD_PV_PCS),',') WITHIN GROUP (ORDER BY PCD_BUILDING_ID, PCD_COMMODITY_SEQ) AS PCD_PV_PCS
              ,LISTAGG((SELECT CMD_NAME FROM CSS_M_CONTACT_TYPE WHERE CMD_CODE = PCD_UPS),',') WITHIN GROUP (ORDER BY PCD_BUILDING_ID, PCD_COMMODITY_SEQ) AS PCD_UPS
              ,LISTAGG((SELECT CMD_NAME FROM CSS_M_CONTACT_TYPE WHERE CMD_CODE = PCD_DRIVE),',') WITHIN GROUP (ORDER BY PCD_BUILDING_ID, PCD_COMMODITY_SEQ) AS PCD_DRIVE
              ,LISTAGG((SELECT CMD_NAME FROM CSS_M_CONTACT_TYPE WHERE CMD_CODE = PCD_OTHER),',') WITHIN GROUP (ORDER BY PCD_BUILDING_ID, PCD_COMMODITY_SEQ) AS PCD_OTHER
-- 2017/05/02 Chg(E) (NPC)yanagi 商材詳細複数件対応
          INTO P_DOWNLOAD.DOI_EXHIGH_VOLTAGE
              ,P_DOWNLOAD.DOI_HIGH_PRESSURE
              ,P_DOWNLOAD.DOI_LOW_PRESSURE
              ,P_DOWNLOAD.DOI_MOTOR
              ,P_DOWNLOAD.DOI_PRIVATE_POWER_GENERATION
              ,P_DOWNLOAD.DOI_CENTRAL_MONITORING
              ,P_DOWNLOAD.DOI_INSTRUMENTATION
              ,P_DOWNLOAD.DOI_TELEMETRY
              ,P_DOWNLOAD.DOI_WATER_QUALITY_METER
              ,P_DOWNLOAD.DOI_LIFT_ROPEWAY
              ,P_DOWNLOAD.DOI_SLUDGE_DRYING_MACHINE
              ,P_DOWNLOAD.DOI_SOLAR_POWER
              ,P_DOWNLOAD.DOI_PV_PCS
              ,P_DOWNLOAD.DOI_UPS
              ,P_DOWNLOAD.DOI_DRIVE
              ,P_DOWNLOAD.DOI_OTHER
        FROM CSS_T_PRODUCT_CONTRACT_DIV
        WHERE PCD_BUILDING_ID = B_ID;
    EXCEPTION
        /************************************************************************************************************************/
        /* 例外処理                                                                                                             */
        /************************************************************************************************************************/
        -- データが見つからない場合の処理
        WHEN NO_DATA_FOUND
        THEN
            P_DOWNLOAD.DOI_BUILDING_ID := B_ID;

        WHEN OTHERS
        THEN
            -- トランザクションの取消
            ROLLBACK;
            -- 出力引数のセット
            OUT_RETCODE := C_STS_ERROR;
            OUT_ERRBUF  := C_PACKAGE_ID || '.' || C_PROGRAM_ID || ':'||SQLERRM;

    END PROC_TDS;

    /********************************************************************************/
    -- 各社建物用途(SELECT)
    /********************************************************************************/
    PROCEDURE PROC_BUILDING_USE_SELECT (
        OUT_ERRBUF      OUT VARCHAR2,  -- エラーメッセージ
        OUT_RETCODE     OUT NUMBER,    -- リターンコード（0:正常 1:警告 9:異常）
        V_CMD_COUNT     OUT NUMBER,
        B_ID            IN CSS_T_BUILDING.BDG_BUILDING_ID%TYPE
    )
    IS
        /********************************************************************************/
        -- 定数定義
        /********************************************************************************/
        C_PROGRAM_ID    CONSTANT VARCHAR2(100) DEFAULT 'PROC_BUILDING_USE_SELECT';

    BEGIN
        --変数初期化
        OUT_ERRBUF  := NULL;            -- エラーメッセージ
        OUT_RETCODE := C_STS_NORMAL;    -- リターンコード（0:正常 1:警告 2:異常）

        SELECT COUNT(CMD_PEGGING_ID)
        INTO V_CMD_COUNT
          FROM CSS_T_COMMODITY
         WHERE CMD_BUILDING_ID = B_ID;

    EXCEPTION
        /************************************************************************************************************************/
        /* 例外処理                                                                                                             */
        /************************************************************************************************************************/
        WHEN OTHERS
        THEN
            -- トランザクションの取消
            ROLLBACK;
            -- 出力引数のセット
            OUT_RETCODE := C_STS_ERROR;
            OUT_ERRBUF  := C_PACKAGE_ID || '.' || C_PROGRAM_ID || ':'||SQLERRM;

    END PROC_BUILDING_USE_SELECT;

    /********************************************************************************/
    -- 各社建物用途(CSS_T_COMMODITY.CMD_PEGGING_ID IS NULL)
    /********************************************************************************/
    PROCEDURE PROC_BUILDING_USE_ISNULL (
        OUT_ERRBUF      OUT VARCHAR2,  -- エラーメッセージ
        OUT_RETCODE     OUT NUMBER,    -- リターンコード（0:正常 1:警告 9:異常）
        P_DOWNLOAD      OUT CSS_T_DOWNLOAD_INFO%ROWTYPE,
        B_ID            IN  CSS_T_BUILDING.BDG_BUILDING_ID%TYPE
    )
    IS
        /********************************************************************************/
        -- 定数定義
        /********************************************************************************/
        C_PROGRAM_ID    CONSTANT VARCHAR2(100) DEFAULT 'PROC_BUILDING_USE_ISNULL';

    BEGIN
        --変数初期化
        OUT_ERRBUF  := NULL;            -- エラーメッセージ
        OUT_RETCODE := C_STS_NORMAL;    -- リターンコード（0:正常 1:警告 2:異常）

        SELECT CMD_BUILDING_ID
              ,LISTAGG(CMD_BUILDING_USES_NAME,',') WITHIN GROUP (ORDER BY CMD_BUILDING_ID) CMD_BUILDING_USES_NAME
          INTO P_DOWNLOAD.DOI_BUILDING_ID
              ,P_DOWNLOAD.DOI_BUILDING_USES_NAME
          FROM (
              SELECT DISTINCT CMD_BUILDING_ID
              --,(SELECT CMD_NAME FROM CSS_M_CONTACT_TYPE WHERE CMD_CODE = CMD_BUILDING_USES_CODE) AS CMD_BUILDING_USES_NAME
              --,BDU_NAME AS CMD_BUILDING_USES_NAME
              ,(SELECT COM_NAME FROM CSS_M_COMMON WHERE COM_KBN = '5' AND COM_CODE = BDU_KBN) || BDU_NAME AS CMD_BUILDING_USES_NAME --各社区分名が出るよう修正 2016/10/25 Add
              FROM CSS_T_COMMODITY
              INNER JOIN CSS_T_BUILDING ON BDG_BUILDING_ID = CMD_BUILDING_ID
-- 2017/06/12 Chg(S) (NPC)yanagi 建物用途の結合条件不足を修正
--              INNER JOIN CSS_M_BUILDING_USES ON BDU_KBN = BDG_BUILDING_KBN AND BDU_CODE = CMD_BUILDING_USES_CODE
              INNER JOIN CSS_M_BUILDING_USES ON BDU_KBN = BDG_BUILDING_KBN AND BDU_CODE = CMD_BUILDING_USES_CODE AND BDU_ATTRIBUTE1 = CMD_COM_USES_CODE
-- 2017/06/12 Chg(E) (NPC)yanagi 建物用途の結合条件不足を修正
              WHERE CMD_BUILDING_ID = B_ID
          )
         GROUP BY CMD_BUILDING_ID;

    EXCEPTION
        /************************************************************************************************************************/
        /* 例外処理                                                                                                             */
        /************************************************************************************************************************/
        -- データが見つからない場合の処理
        WHEN NO_DATA_FOUND
        THEN
            P_DOWNLOAD.DOI_BUILDING_ID := B_ID;

        WHEN OTHERS
        THEN
            -- トランザクションの取消
            ROLLBACK;
            -- 出力引数のセット
            OUT_RETCODE := C_STS_ERROR;
            OUT_ERRBUF  := C_PACKAGE_ID || '.' || C_PROGRAM_ID || ':'||SQLERRM;

    END PROC_BUILDING_USE_ISNULL;


    /********************************************************************************/
    -- 各社建物用途(CSS_T_COMMODITY.CMD_PEGGING_ID IS NOT NULL)
    /********************************************************************************/
    PROCEDURE PROC_BUILDING_USE (
        OUT_ERRBUF      OUT VARCHAR2,  -- エラーメッセージ
        OUT_RETCODE     OUT NUMBER,    -- リターンコード（0:正常 1:警告 9:異常）
        P_DOWNLOAD      OUT CSS_T_DOWNLOAD_INFO%ROWTYPE,
        B_ID            IN  CSS_T_BUILDING.BDG_BUILDING_ID%TYPE
    )
    IS
        /********************************************************************************/
        -- 定数定義
        /********************************************************************************/
        C_PROGRAM_ID    CONSTANT VARCHAR2(100) DEFAULT 'PROC_BUILDING_USE';

    BEGIN
        --変数初期化
        OUT_ERRBUF  := NULL;            -- エラーメッセージ
        OUT_RETCODE := C_STS_NORMAL;    -- リターンコード（0:正常 1:警告 2:異常）

        SELECT CMD_BUILDING_ID
              ,LISTAGG(CMD_BUILDING_USES_NAME,',') WITHIN GROUP (ORDER BY CMD_BUILDING_ID) CMD_BUILDING_USES_NAME
          INTO P_DOWNLOAD.DOI_BUILDING_ID
              ,P_DOWNLOAD.DOI_BUILDING_USES_NAME
          FROM (
              SELECT DISTINCT CMD_BUILDING_ID
              --,(SELECT CMD_NAME FROM CSS_M_CONTACT_TYPE WHERE CMD_CODE = CMD_BUILDING_USES_CODE) AS CMD_BUILDING_USES_NAME
              --,BDU_NAME AS CMD_BUILDING_USES_NAME
              ,(SELECT COM_NAME FROM CSS_M_COMMON WHERE COM_KBN = '5' AND COM_CODE = BDU_KBN) || BDU_NAME AS CMD_BUILDING_USES_NAME --各社区分名が出るよう修正 2016/10/25 Add
              FROM CSS_T_COMMODITY
-- 2017/06/12 Chg(S) (NPC)yanagi 建物用途の結合条件不足を修正
--              INNER JOIN CSS_M_BUILDING_USES ON BDU_KBN = (SELECT BDG_BUILDING_KBN FROM CSS_T_BUILDING WHERE BDG_BUILDING_ID = CSS_T_COMMODITY.CMD_BUILDING_ID) AND BDU_CODE = CMD_BUILDING_USES_CODE
              INNER JOIN CSS_M_BUILDING_USES ON BDU_KBN = (SELECT BDG_BUILDING_KBN FROM CSS_T_BUILDING WHERE BDG_BUILDING_ID = CSS_T_COMMODITY.CMD_BUILDING_ID) AND BDU_CODE = CMD_BUILDING_USES_CODE AND BDU_ATTRIBUTE1 = CMD_COM_USES_CODE
-- 2017/06/12 Chg(E) (NPC)yanagi 建物用途の結合条件不足を修正
              WHERE CMD_BUILDING_ID = B_ID
          )
         GROUP BY CMD_BUILDING_ID;

    EXCEPTION
        /************************************************************************************************************************/
        /* 例外処理                                                                                                             */
        /************************************************************************************************************************/
        -- データが見つからない場合の処理
        WHEN NO_DATA_FOUND
        THEN
            P_DOWNLOAD.DOI_BUILDING_ID := B_ID;

        WHEN OTHERS
        THEN
            -- トランザクションの取消
            ROLLBACK;
            -- 出力引数のセット
            OUT_RETCODE := C_STS_ERROR;
            OUT_ERRBUF  := C_PACKAGE_ID || '.' || C_PROGRAM_ID || ':'||SQLERRM;

    END PROC_BUILDING_USE;

    /********************************************************************************/
    -- テナントのグループ会社名（複数表示）
    /********************************************************************************/
    PROCEDURE PROC_TENANT_NAME (
        OUT_ERRBUF      OUT VARCHAR2,  -- エラーメッセージ
        OUT_RETCODE     OUT NUMBER,    -- リターンコード（0:正常 1:警告 9:異常）
        P_DOWNLOAD      OUT CSS_T_DOWNLOAD_INFO%ROWTYPE,
        B_ID            IN  CSS_T_BUILDING.BDG_BUILDING_ID%TYPE
    )
    IS
        /********************************************************************************/
        -- 定数定義
        /********************************************************************************/
        C_PROGRAM_ID    CONSTANT VARCHAR2(100) DEFAULT 'PROC_TENANT_NAME';

    BEGIN
        SELECT BDI_BUILDING_ID
              ,LISTAGG(TEI_COMPANY_NAME,',') WITHIN GROUP (ORDER BY BDI_BUILDING_ID) TEI_COMPANY_NAME
          INTO P_DOWNLOAD.DOI_BUILDING_ID
              ,P_DOWNLOAD.DOI_COMPANY_NAME
          FROM (
              SELECT BDI_BUILDING_ID 
              ,TEI_COMPANY_NAME
              FROM CSS_T_BUILDING_INFO BI
              INNER JOIN CSS_T_TENANT TT ON( BI.BDI_BUILDING_ID = TT.TNT_BUILDING_ID )
              INNER JOIN CSS_M_TENANT_INFO TI ON( TT.TNT_TENANT_CODE = TI.TEI_TENANT_ID )
             WHERE BDI_TENANT_FLG = 'T'
               AND BDI_BUILDING_ID = B_ID
          )
         GROUP BY BDI_BUILDING_ID;

    EXCEPTION
        /************************************************************************************************************************/
        /* 例外処理                                                                                                             */
        /************************************************************************************************************************/
        -- データが見つからない場合の処理
        WHEN NO_DATA_FOUND
        THEN
            P_DOWNLOAD.DOI_BUILDING_ID := B_ID;

        WHEN OTHERS
        THEN
            -- トランザクションの取消
            ROLLBACK;
            -- 出力引数のセット
            OUT_RETCODE := C_STS_ERROR;
            OUT_ERRBUF  := C_PACKAGE_ID || '.' || C_PROGRAM_ID || ':'||SQLERRM;

    END PROC_TENANT_NAME;


    /********************************************************************************/
    -- 2017/03/24 Add
    -- A/O、G/C、S/Cと商材毎の最終更新日、最終更新者
    /********************************************************************************/
    PROCEDURE PROC_COMMODITY_INFO (
        OUT_ERRBUF      OUT VARCHAR2,  -- エラーメッセージ
        OUT_RETCODE     OUT NUMBER,    -- リターンコード（0:正常 1:警告 9:異常）
        P_DOWNLOAD      OUT CSS_T_DOWNLOAD_INFO%ROWTYPE,
        B_ID            IN  CSS_T_BUILDING.BDG_BUILDING_ID%TYPE
    )
    IS
        /********************************************************************************/
        -- 定数定義
        /********************************************************************************/
        C_PROGRAM_ID    CONSTANT VARCHAR2(100) DEFAULT 'PROC_COMMODITY_INFO';

    BEGIN
        SELECT COM1.CMD_BUILDING_ID
             , LISTAGG(CMD_AO,',') WITHIN GROUP (ORDER BY COM1.CMD_COMMODITY_CODE) AS CMD_AO
             , LISTAGG(CMD_GC,',') WITHIN GROUP (ORDER BY COM1.CMD_COMMODITY_CODE) AS CMD_GC
             , LISTAGG(CMD_SC,',') WITHIN GROUP (ORDER BY COM1.CMD_COMMODITY_CODE) AS CMD_SC
             , MAX(TO_CHAR(ELEVATOR_DATE, 'YYYY/MM/DD HH24:MI:SS')) AS ELEVATOR_DATE
             , MAX(ELEVATOR_ID) AS ELEVATOR_ID
             , MAX(TO_CHAR(AIR_CON_DATE, 'YYYY/MM/DD HH24:MI:SS')) AS AIR_CON_DATE
             , MAX(AIR_CON_ID) AS AIR_CON_ID
             , MAX(TO_CHAR(POWER_SUPPLY_DATE, 'YYYY/MM/DD HH24:MI:SS')) AS POWER_SUPPLY_DATE
             , MAX(POWER_SUPPLY_ID) AS POWER_SUPPLY_ID
             , MAX(TO_CHAR(ILLUMINATION_DATE, 'YYYY/MM/DD HH24:MI:SS')) AS ILLUMINATION_DATE
             , MAX(ILLUMINATION_ID) AS ILLUMINATION_ID
             , MAX(TO_CHAR(EMS_DATE, 'YYYY/MM/DD HH24:MI:SS')) AS EMS_DATE -- 2017/08/17 Add
             , MAX(EMS_ID) AS EMS_ID -- 2017/08/17 Add
             , MAX(TO_CHAR(OTHER_DATE, 'YYYY/MM/DD HH24:MI:SS')) AS OTHER_DATE
             , MAX(OTHER_ID) AS OTHER_ID
          INTO P_DOWNLOAD.DOI_BUILDING_ID
             , P_DOWNLOAD.DOI_AO
             , P_DOWNLOAD.DOI_GC
             , P_DOWNLOAD.DOI_SC
             , P_DOWNLOAD.DOI_ELEVATOR_UPDATE_DATE
             , P_DOWNLOAD.DOI_ELEVATOR_UPDATE_ID
             , P_DOWNLOAD.DOI_AIR_CON_UPDATE_DATE
             , P_DOWNLOAD.DOI_AIR_CON_UPDATE_ID
             , P_DOWNLOAD.DOI_POWER_SUPPLY_UPDATE_DATE
             , P_DOWNLOAD.DOI_POWER_SUPPLY_UPDATE_ID
             , P_DOWNLOAD.DOI_ILLUMINATION_UPDATE_DATE
             , P_DOWNLOAD.DOI_ILLUMINATION_UPDATE_ID
             , P_DOWNLOAD.DOI_EMS_UPDATE_DATE -- 2017/08/17 Add
             , P_DOWNLOAD.DOI_EMS_UPDATE_ID -- 2017/08/17 Add
             , P_DOWNLOAD.DOI_OTHER_UPDATE_DATE
             , P_DOWNLOAD.DOI_OTHER_UPDATE_ID
          FROM (SELECT CMD_BUILDING_ID
                     , CMD_COMMODITY_CODE
                     , CMD_AO
                     , CMD_GC
                     , CMD_SC
                  FROM CSS_T_COMMODITY
                 WHERE CMD_BUILDING_ID = B_ID
               ) COM1
             , (SELECT CMD_BUILDING_ID
                     , CMD_COMMODITY_CODE
-- 2017/08/17 Chg<S> EMSとその他を入れ替え
--                     , DECODE(CMD_COMMODITY_CODE, '01', CMD_UPDATE_DATE, NULL) AS ELEVATOR_DATE
--                     , DECODE(CMD_COMMODITY_CODE, '01', (SELECT LOG_USER_NAME FROM CSS_T_LOGIN_USER WHERE LOG_USER_ID = CMD_UPDATE_ID), NULL) AS ELEVATOR_ID
--                     , DECODE(CMD_COMMODITY_CODE, '02', CMD_UPDATE_DATE, NULL) AS AIR_CON_DATE
--                     , DECODE(CMD_COMMODITY_CODE, '02', (SELECT LOG_USER_NAME FROM CSS_T_LOGIN_USER WHERE LOG_USER_ID = CMD_UPDATE_ID), NULL) AS AIR_CON_ID
--                     , DECODE(CMD_COMMODITY_CODE, '03', CMD_UPDATE_DATE, NULL) AS POWER_SUPPLY_DATE
--                     , DECODE(CMD_COMMODITY_CODE, '03', (SELECT LOG_USER_NAME FROM CSS_T_LOGIN_USER WHERE LOG_USER_ID = CMD_UPDATE_ID), NULL) AS POWER_SUPPLY_ID
--                     , DECODE(CMD_COMMODITY_CODE, '04', CMD_UPDATE_DATE, NULL) AS ILLUMINATION_DATE
--                     , DECODE(CMD_COMMODITY_CODE, '04', (SELECT LOG_USER_NAME FROM CSS_T_LOGIN_USER WHERE LOG_USER_ID = CMD_UPDATE_ID), NULL) AS ILLUMINATION_ID
--                     , DECODE(CMD_COMMODITY_CODE, '05', CMD_UPDATE_DATE, NULL) AS OTHER_DATE
--                     , DECODE(CMD_COMMODITY_CODE, '05', (SELECT LOG_USER_NAME FROM CSS_T_LOGIN_USER WHERE LOG_USER_ID = CMD_UPDATE_ID), NULL) AS OTHER_ID
                     , DECODE(CMD_COMMODITY_CODE, P_COMMON.C_COM_EL, CMD_UPDATE_DATE, NULL) AS ELEVATOR_DATE
                     , DECODE(CMD_COMMODITY_CODE, P_COMMON.C_COM_EL, (SELECT LOG_USER_NAME FROM CSS_T_LOGIN_USER WHERE LOG_USER_ID = CMD_UPDATE_ID), NULL) AS ELEVATOR_ID
                     , DECODE(CMD_COMMODITY_CODE, P_COMMON.C_COM_AC, CMD_UPDATE_DATE, NULL) AS AIR_CON_DATE
                     , DECODE(CMD_COMMODITY_CODE, P_COMMON.C_COM_AC, (SELECT LOG_USER_NAME FROM CSS_T_LOGIN_USER WHERE LOG_USER_ID = CMD_UPDATE_ID), NULL) AS AIR_CON_ID
                     , DECODE(CMD_COMMODITY_CODE, P_COMMON.C_COM_PS, CMD_UPDATE_DATE, NULL) AS POWER_SUPPLY_DATE
                     , DECODE(CMD_COMMODITY_CODE, P_COMMON.C_COM_PS, (SELECT LOG_USER_NAME FROM CSS_T_LOGIN_USER WHERE LOG_USER_ID = CMD_UPDATE_ID), NULL) AS POWER_SUPPLY_ID
                     , DECODE(CMD_COMMODITY_CODE, P_COMMON.C_COM_IL, CMD_UPDATE_DATE, NULL) AS ILLUMINATION_DATE
                     , DECODE(CMD_COMMODITY_CODE, P_COMMON.C_COM_IL, (SELECT LOG_USER_NAME FROM CSS_T_LOGIN_USER WHERE LOG_USER_ID = CMD_UPDATE_ID), NULL) AS ILLUMINATION_ID
                     , DECODE(CMD_COMMODITY_CODE, P_COMMON.C_COM_C1, CMD_UPDATE_DATE, NULL) AS EMS_DATE
                     , DECODE(CMD_COMMODITY_CODE, P_COMMON.C_COM_C1, (SELECT LOG_USER_NAME FROM CSS_T_LOGIN_USER WHERE LOG_USER_ID = CMD_UPDATE_ID), NULL) AS EMS_ID
                     , DECODE(CMD_COMMODITY_CODE, P_COMMON.C_COM_OT, CMD_UPDATE_DATE, NULL) AS OTHER_DATE
                     , DECODE(CMD_COMMODITY_CODE, P_COMMON.C_COM_OT, (SELECT LOG_USER_NAME FROM CSS_T_LOGIN_USER WHERE LOG_USER_ID = CMD_UPDATE_ID), NULL) AS OTHER_ID
-- 2017/08/17 Chg<E>
                     , ROW_NUMBER() OVER (PARTITION BY CMD_COMMODITY_CODE ORDER BY CMD_UPDATE_DATE DESC) AS CMD_MAX_UPDATED_ORDER
                  FROM CSS_T_COMMODITY
                 WHERE CMD_BUILDING_ID = B_ID
              ) COM2
         WHERE COM1.CMD_BUILDING_ID = COM2.CMD_BUILDING_ID 
           AND COM1.CMD_COMMODITY_CODE = COM2.CMD_COMMODITY_CODE
           AND CMD_MAX_UPDATED_ORDER = 1
         GROUP BY COM1.CMD_BUILDING_ID;

    EXCEPTION
        /************************************************************************************************************************/
        /* 例外処理                                                                                                             */
        /************************************************************************************************************************/
        -- データが見つからない場合の処理
        WHEN NO_DATA_FOUND
        THEN
            P_DOWNLOAD.DOI_BUILDING_ID := B_ID;

        WHEN OTHERS
        THEN
            -- トランザクションの取消
            ROLLBACK;
            -- 出力引数のセット
            OUT_RETCODE := C_STS_ERROR;
            OUT_ERRBUF  := C_PACKAGE_ID || '.' || C_PROGRAM_ID || ':'||SQLERRM;

    END PROC_COMMODITY_INFO;

    /********************************************************************************/
    -- INSERT
    /********************************************************************************/
    PROCEDURE PROC_DOWNLOAD_INSERT (
        OUT_ERRBUF      OUT VARCHAR2,  -- エラーメッセージ
        OUT_RETCODE     OUT NUMBER,    -- リターンコード（0:正常 1:警告 9:異常）
        P_DOWNLOAD_TABLE    IN    DOWNLOAD_TYPE
    )
    IS
        /********************************************************************************/
        -- 定数定義
        /********************************************************************************/
        C_PROGRAM_ID    CONSTANT VARCHAR2(100) DEFAULT 'PROC_DOWNLOAD_INSERT';
        START_CNT NUMBER := 0;
        END_CNT   NUMBER;
        COMMIT_CNT NUMBER := 1000;
    BEGIN
        --変数初期化
        OUT_ERRBUF  := NULL;            -- エラーメッセージ
        OUT_RETCODE := C_STS_NORMAL;    -- リターンコード（0:正常 1:警告 2:異常）
        LOOP
            IF (START_CNT + COMMIT_CNT - 1) > P_DOWNLOAD_TABLE.LAST THEN
               END_CNT := P_DOWNLOAD_TABLE.LAST;
            ELSE
               END_CNT := START_CNT + COMMIT_CNT -1;
            END IF;
            FORALL I IN START_CNT .. END_CNT
                INSERT INTO CSS_T_DOWNLOAD_INFO VALUES P_DOWNLOAD_TABLE(I);

            START_CNT := START_CNT + COMMIT_CNT;

            -- COMMIT_CNTごとにCOMMITする
            COMMIT;
            EXIT WHEN START_CNT > P_DOWNLOAD_TABLE.LAST;
        END LOOP;

    EXCEPTION
        /************************************************************************************************************************/
        /* 例外処理                                                                                                             */
        /************************************************************************************************************************/
        WHEN OTHERS
        THEN
            -- トランザクションの取消
            ROLLBACK;
            -- 出力引数のセット
            OUT_RETCODE := C_STS_ERROR;
            OUT_ERRBUF  := C_PACKAGE_ID || '.' || C_PROGRAM_ID || ':'||SQLERRM;

    END PROC_DOWNLOAD_INSERT;

    /********************************************************************************/
    -- メイン処理
    /********************************************************************************/
    PROCEDURE PROC_MAIN(
                IN_BUILDING_ID  IN CSS_T_BUILDING.BDG_BUILDING_ID%TYPE,
                OUT_ERRBUF      OUT VARCHAR2,    -- エラーメッセージ
                OUT_RETCODE     OUT NUMBER       -- リターンコード（0:正常 1:警告 9:異常）
    ) IS

        /********************************************************************************/
        -- 定数定義
        /********************************************************************************/
        C_PROGRAM_ID        CONSTANT VARCHAR2(100) DEFAULT 'PROC_MAIN';
        SUB_PROC_ERR        EXCEPTION;

        /***************************************************************************************************/
        -- カーソル定義
        -- 変数定義
        /********************************************************************************/
        WK_ERR_BUF          VARCHAR2(2000);
        WK_ERR_CODE         NUMBER;
        P_DOWNLOAD   CSS_T_DOWNLOAD_INFO%ROWTYPE;
        P_DOWNLOAD_TABLE    DOWNLOAD_TYPE;
        V_CMD_COUNT        NUMBER;

        /*************************************************************
        /********************************************************************************/
        -- 駆動表取得取得カーソル
       CURSOR CS_BUILDING(IN_BUILDING_ID IN CSS_T_BUILDING.BDG_BUILDING_ID%TYPE)
       IS
        SELECT *
          FROM CSS_T_BUILDING B
-- 2017/05/02 Del(S) (NPC)yanagi 複数件数取得をできないようにする
--          LEFT OUTER
--          JOIN CSS_T_PRODUCT_CONTRACT_DIV P ON B.BDG_BUILDING_ID = P.PCD_BUILDING_ID
-- 2017/05/02 Del(E) (NPC)yanagi 複数件数取得をできないようにする
              ,CSS_T_BUILDING_INFO I
         WHERE B.BDG_BUILDING_ID = I.BDI_BUILDING_ID
           AND B.BDG_HIMO_FLG IN('0', '1')
           AND B.BDG_BUILDING_ID = (CASE WHEN TO_CHAR(IN_BUILDING_ID) IS NULL THEN B.BDG_BUILDING_ID ELSE TO_NUMBER(IN_BUILDING_ID) END)
           --AND (I.BDI_TENANT_FLG ! = 'T' OR I.BDI_TENANT_FLG IS NULL)
         ORDER BY B.BDG_ADDRESS
                 ,B.BDG_BUILDING_NAME;

    BEGIN

        --変数初期化
        P_SYSDATE   := SYSDATE;
        OUT_ERRBUF  := NULL;         -- エラーメッセージ
        OUT_RETCODE := C_STS_NORMAL; -- リターンコード（0:正常 1:警告 2:異常）

        -- TRUNCATE
        IF IN_BUILDING_ID IS NULL
        THEN
            EXECUTE IMMEDIATE 'TRUNCATE TABLE CSS_T_DOWNLOAD_INFO';
        ELSE
            DELETE CSS_T_DOWNLOAD_INFO WHERE DOI_BUILDING_ID = IN_BUILDING_ID;
        END IF;

        P_DOWNLOAD_TABLE.DELETE;
        P_DATA_CNT := 0;

        -- カーソルオープン
        FOR CR_BUILDING IN CS_BUILDING(IN_BUILDING_ID)
        LOOP
            -- (TCC)MJ数、製品区分、出荷年月（出荷年＋出荷月）
            IF CR_BUILDING.BDG_BUILDING_KBN = C_BUIL_KBN_TCC
            THEN
                PROC_DOWNLOAD_TCC(WK_ERR_BUF, WK_ERR_CODE, P_DOWNLOAD, CR_BUILDING.BDG_BUILDING_ID);
                P_DOWNLOAD_TABLE(P_DATA_CNT).DOI_BUILDING_ID := P_DOWNLOAD.DOI_BUILDING_ID;
                P_DOWNLOAD_TABLE(P_DATA_CNT).DOI_FLOOR_SCALE := P_DOWNLOAD.DOI_FLOOR_SCALE;
                P_DOWNLOAD_TABLE(P_DATA_CNT).DOI_PRODUCT_KBN := P_DOWNLOAD.DOI_PRODUCT_KBN;
                P_DOWNLOAD_TABLE(P_DATA_CNT).DOI_SHIPPING_DATE := P_DOWNLOAD.DOI_SHIPPING_DATE;
                P_DOWNLOAD_TABLE(P_DATA_CNT).DOI_HP := P_DOWNLOAD.DOI_HP;

                IF WK_ERR_CODE <> C_STS_NORMAL
                THEN
                    RAISE SUB_PROC_ERR;
                END IF;

            -- (TELC)エレベータ台数、エスカレータ台数、FS開始年月（FS開始年月日の一番古い値）
            -- 2017/03/23 Add (TELC)管理番号、延床、フロア数 を追加
            ELSIF CR_BUILDING.BDG_BUILDING_KBN = C_BUIL_KBN_TELC
            THEN
                PROC_DOWNLOAD_TELC(WK_ERR_BUF, WK_ERR_CODE, P_DOWNLOAD, CR_BUILDING.BDG_BUILDING_ID);
                P_DOWNLOAD_TABLE(P_DATA_CNT).DOI_BUILDING_ID := P_DOWNLOAD.DOI_BUILDING_ID;
                P_DOWNLOAD_TABLE(P_DATA_CNT).DOI_ELEVATOR := P_DOWNLOAD.DOI_ELEVATOR;
                P_DOWNLOAD_TABLE(P_DATA_CNT).DOI_ESCALATOR := P_DOWNLOAD.DOI_ESCALATOR;
                P_DOWNLOAD_TABLE(P_DATA_CNT).DOI_COMPLETION_DATE := P_DOWNLOAD.DOI_COMPLETION_DATE;
                -- 2017/03/23 Add (TELC)管理番号、延床、フロア数 を追加
                P_DOWNLOAD_TABLE(P_DATA_CNT).DOI_CONTROL_NUMBER := P_DOWNLOAD.DOI_CONTROL_NUMBER;
                P_DOWNLOAD_TABLE(P_DATA_CNT).DOI_TOTAL_FLOOR_SPACE := P_DOWNLOAD.DOI_TOTAL_FLOOR_SPACE;
                P_DOWNLOAD_TABLE(P_DATA_CNT).DOI_FLOOR_SCALE2 := P_DOWNLOAD.DOI_FLOOR_SCALE2;
                IF WK_ERR_CODE <> C_STS_NORMAL
                THEN
                    RAISE SUB_PROC_ERR;
                END IF;

            END IF;

            -- ＴＤＳの商材情報
            PROC_TDS(WK_ERR_BUF, WK_ERR_CODE, P_DOWNLOAD, CR_BUILDING.BDG_BUILDING_ID);
            P_DOWNLOAD_TABLE(P_DATA_CNT).DOI_BUILDING_ID := P_DOWNLOAD.DOI_BUILDING_ID;
            P_DOWNLOAD_TABLE(P_DATA_CNT).DOI_EXHIGH_VOLTAGE := P_DOWNLOAD.DOI_EXHIGH_VOLTAGE;
            P_DOWNLOAD_TABLE(P_DATA_CNT).DOI_HIGH_PRESSURE := P_DOWNLOAD.DOI_HIGH_PRESSURE;
            P_DOWNLOAD_TABLE(P_DATA_CNT).DOI_LOW_PRESSURE := P_DOWNLOAD.DOI_LOW_PRESSURE;
            P_DOWNLOAD_TABLE(P_DATA_CNT).DOI_MOTOR := P_DOWNLOAD.DOI_MOTOR;
            P_DOWNLOAD_TABLE(P_DATA_CNT).DOI_PRIVATE_POWER_GENERATION := P_DOWNLOAD.DOI_PRIVATE_POWER_GENERATION;
            P_DOWNLOAD_TABLE(P_DATA_CNT).DOI_CENTRAL_MONITORING := P_DOWNLOAD.DOI_CENTRAL_MONITORING;
            P_DOWNLOAD_TABLE(P_DATA_CNT).DOI_INSTRUMENTATION := P_DOWNLOAD.DOI_INSTRUMENTATION;
            P_DOWNLOAD_TABLE(P_DATA_CNT).DOI_TELEMETRY := P_DOWNLOAD.DOI_TELEMETRY;
            P_DOWNLOAD_TABLE(P_DATA_CNT).DOI_WATER_QUALITY_METER := P_DOWNLOAD.DOI_WATER_QUALITY_METER;
            P_DOWNLOAD_TABLE(P_DATA_CNT).DOI_LIFT_ROPEWAY := P_DOWNLOAD.DOI_LIFT_ROPEWAY;
            P_DOWNLOAD_TABLE(P_DATA_CNT).DOI_SLUDGE_DRYING_MACHINE := P_DOWNLOAD.DOI_SLUDGE_DRYING_MACHINE;
            P_DOWNLOAD_TABLE(P_DATA_CNT).DOI_SOLAR_POWER := P_DOWNLOAD.DOI_SOLAR_POWER;
            P_DOWNLOAD_TABLE(P_DATA_CNT).DOI_PV_PCS := P_DOWNLOAD.DOI_PV_PCS;
            P_DOWNLOAD_TABLE(P_DATA_CNT).DOI_UPS := P_DOWNLOAD.DOI_UPS;
            P_DOWNLOAD_TABLE(P_DATA_CNT).DOI_DRIVE := P_DOWNLOAD.DOI_DRIVE;
            P_DOWNLOAD_TABLE(P_DATA_CNT).DOI_OTHER := P_DOWNLOAD.DOI_OTHER;

            IF WK_ERR_CODE <> C_STS_NORMAL

            THEN
                RAISE SUB_PROC_ERR;
            END IF;

            -- 各社建物用途
            PROC_BUILDING_USE_SELECT(WK_ERR_BUF, WK_ERR_CODE, V_CMD_COUNT, CR_BUILDING.BDG_BUILDING_ID);
            IF V_CMD_COUNT != 0
            THEN
                PROC_BUILDING_USE_ISNULL(WK_ERR_BUF, WK_ERR_CODE, P_DOWNLOAD, CR_BUILDING.BDG_BUILDING_ID);
                P_DOWNLOAD_TABLE(P_DATA_CNT).DOI_BUILDING_ID := P_DOWNLOAD.DOI_BUILDING_ID;
                P_DOWNLOAD_TABLE(P_DATA_CNT).DOI_BUILDING_USES_NAME := P_DOWNLOAD.DOI_BUILDING_USES_NAME;

            ELSE
                PROC_BUILDING_USE(WK_ERR_BUF, WK_ERR_CODE, P_DOWNLOAD, CR_BUILDING.BDG_BUILDING_ID);
                P_DOWNLOAD_TABLE(P_DATA_CNT).DOI_BUILDING_ID := P_DOWNLOAD.DOI_BUILDING_ID;
                P_DOWNLOAD_TABLE(P_DATA_CNT).DOI_BUILDING_USES_NAME := P_DOWNLOAD.DOI_BUILDING_USES_NAME;

            END IF;

            IF WK_ERR_CODE <> C_STS_NORMAL
            THEN
                RAISE SUB_PROC_ERR;
            END IF;

            -- テナントのグループ会社名（複数表示）
            PROC_TENANT_NAME(WK_ERR_BUF, WK_ERR_CODE, P_DOWNLOAD, CR_BUILDING.BDG_BUILDING_ID);
            P_DOWNLOAD_TABLE(P_DATA_CNT).DOI_BUILDING_ID := P_DOWNLOAD.DOI_BUILDING_ID;
            P_DOWNLOAD_TABLE(P_DATA_CNT).DOI_COMPANY_NAME := P_DOWNLOAD.DOI_COMPANY_NAME;

            IF WK_ERR_CODE <> C_STS_NORMAL
            THEN
                RAISE SUB_PROC_ERR;
            END IF;

            -- 2017/03/23 Add Start
            -- A/O、G/C、S/Cと商材毎の最終更新日、最終更新者
            PROC_COMMODITY_INFO(WK_ERR_BUF, WK_ERR_CODE, P_DOWNLOAD, CR_BUILDING.BDG_BUILDING_ID);
            P_DOWNLOAD_TABLE(P_DATA_CNT).DOI_AO := P_DOWNLOAD.DOI_AO;
            P_DOWNLOAD_TABLE(P_DATA_CNT).DOI_GC := P_DOWNLOAD.DOI_GC;
            P_DOWNLOAD_TABLE(P_DATA_CNT).DOI_SC := P_DOWNLOAD.DOI_SC;
            P_DOWNLOAD_TABLE(P_DATA_CNT).DOI_ELEVATOR_UPDATE_DATE := P_DOWNLOAD.DOI_ELEVATOR_UPDATE_DATE;
            P_DOWNLOAD_TABLE(P_DATA_CNT).DOI_ELEVATOR_UPDATE_ID := P_DOWNLOAD.DOI_ELEVATOR_UPDATE_ID;
            P_DOWNLOAD_TABLE(P_DATA_CNT).DOI_AIR_CON_UPDATE_DATE := P_DOWNLOAD.DOI_AIR_CON_UPDATE_DATE;
            P_DOWNLOAD_TABLE(P_DATA_CNT).DOI_AIR_CON_UPDATE_ID := P_DOWNLOAD.DOI_AIR_CON_UPDATE_ID;
            P_DOWNLOAD_TABLE(P_DATA_CNT).DOI_POWER_SUPPLY_UPDATE_DATE := P_DOWNLOAD.DOI_POWER_SUPPLY_UPDATE_DATE;
            P_DOWNLOAD_TABLE(P_DATA_CNT).DOI_POWER_SUPPLY_UPDATE_ID := P_DOWNLOAD.DOI_POWER_SUPPLY_UPDATE_ID;
            P_DOWNLOAD_TABLE(P_DATA_CNT).DOI_ILLUMINATION_UPDATE_DATE := P_DOWNLOAD.DOI_ILLUMINATION_UPDATE_DATE;
            P_DOWNLOAD_TABLE(P_DATA_CNT).DOI_ILLUMINATION_UPDATE_ID := P_DOWNLOAD.DOI_ILLUMINATION_UPDATE_ID;
            P_DOWNLOAD_TABLE(P_DATA_CNT).DOI_EMS_UPDATE_DATE := P_DOWNLOAD.DOI_EMS_UPDATE_DATE; -- 2017/08/17 Add
            P_DOWNLOAD_TABLE(P_DATA_CNT).DOI_EMS_UPDATE_ID := P_DOWNLOAD.DOI_EMS_UPDATE_ID; -- 2017/08/17 Add
            P_DOWNLOAD_TABLE(P_DATA_CNT).DOI_OTHER_UPDATE_DATE := P_DOWNLOAD.DOI_OTHER_UPDATE_DATE;
            P_DOWNLOAD_TABLE(P_DATA_CNT).DOI_OTHER_UPDATE_ID := P_DOWNLOAD.DOI_OTHER_UPDATE_ID;
            -- システム連動の更新日、更新者
            P_DOWNLOAD_TABLE(P_DATA_CNT).DOI_RELATION_DATE := TO_CHAR(P_SYSDATE, 'YYYY/MM/DD HH24:MI:SS');
            P_DOWNLOAD_TABLE(P_DATA_CNT).DOI_RELATION_ID := C_SYS_USERID;
            -- 登録者ID、登録日時、更新者ID、更新者日時
            P_DOWNLOAD_TABLE(P_DATA_CNT).DOI_CREATE_ID := P_USERID;
            P_DOWNLOAD_TABLE(P_DATA_CNT).DOI_CREATE_DATE := P_SYSDATE;
            P_DOWNLOAD_TABLE(P_DATA_CNT).DOI_UPDATE_ID := P_USERID;
            P_DOWNLOAD_TABLE(P_DATA_CNT).DOI_UPDATE_DATE := P_SYSDATE;
            -- 2017/03/23 Add End

            P_DATA_CNT := P_DATA_CNT + 1;

        END LOOP;

        -- INSERT
        PROC_DOWNLOAD_INSERT(WK_ERR_BUF, WK_ERR_CODE, P_DOWNLOAD_TABLE);

        IF WK_ERR_CODE <> C_STS_NORMAL
        THEN
             RAISE SUB_PROC_ERR;
        END IF;

        -- 出力引数のセット
        OUT_RETCODE := C_STS_NORMAL;
        OUT_ERRBUF  := NULL;

    EXCEPTION
        /************************************************************************************************************************/
        /* 例外処理                                                                                                             */
        /************************************************************************************************************************/
        WHEN SUB_PROC_ERR
        THEN
            -- トランザクションの取消
            ROLLBACK;
            -- 出力引数のセット
            OUT_RETCODE := C_STS_ERROR;
            OUT_ERRBUF  := WK_ERR_BUF;
        WHEN OTHERS
        THEN
            -- トランザクションの取消
            ROLLBACK;
            -- 出力引数のセット
            OUT_RETCODE := C_STS_ERROR;
            OUT_ERRBUF  := C_PACKAGE_ID || '.' || C_PROGRAM_ID || ':' ||SQLERRM;

    END PROC_MAIN;

END P_DOWNLOAD;
/
