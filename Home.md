package jp.co.dnp.pssgw.payment.gw.service.paylogic.dealout2.impl;

import java.util.Date;
import java.util.HashMap;
import java.util.List;
import java.util.Map;

import org.hibernate.HibernateException;
import org.hibernate.ObjectNotFoundException;

import jp.co.dnp.pssgw.payment.core.db.dao.common.TerminalDao;
import jp.co.dnp.pssgw.payment.core.db.entity.common.ClientCompanyEntity;
import jp.co.dnp.pssgw.payment.core.db.entity.common.CreditTerminalEntity;
import jp.co.dnp.pssgw.payment.core.db.entity.common.DepartmentEntity;
import jp.co.dnp.pssgw.payment.core.db.entity.common.DpointTerminalEntity;
import jp.co.dnp.pssgw.payment.core.db.entity.common.GinrenTerminalEntity;
import jp.co.dnp.pssgw.payment.core.db.entity.common.HousePointTerminalEntity;
import jp.co.dnp.pssgw.payment.core.db.entity.common.HousePrepaidTerminalEntity;
import jp.co.dnp.pssgw.payment.core.db.entity.common.PontaTerminalEntity;
import jp.co.dnp.pssgw.payment.core.db.entity.common.RkPointTerminalEntity;
import jp.co.dnp.pssgw.payment.core.db.entity.common.StoreEntity;
import jp.co.dnp.pssgw.payment.core.db.entity.common.TerminalCategoryEntity;
import jp.co.dnp.pssgw.payment.core.db.entity.common.TerminalEntity;
import jp.co.dnp.pssgw.payment.core.db.session.DatabaseSession;
import jp.co.dnp.pssgw.payment.core.util.DateUtility;
import jp.co.dnp.pssgw.payment.gw.PaymentException;
import jp.co.dnp.pssgw.payment.gw.PaymentRequest;
import jp.co.dnp.pssgw.payment.gw.PaymentResponse;
import jp.co.dnp.pssgw.payment.gw.constants.PaymentConst;
import jp.co.dnp.pssgw.payment.gw.constants.PaymentErrorCode;
import jp.co.dnp.pssgw.payment.gw.constants.enums.PaymentWay;
import jp.co.dnp.pssgw.payment.gw.constants.enums.RemovedUid;
import jp.co.dnp.pssgw.payment.gw.service.paylogic.dealout2.PaymentLogicTerminalFunction;

/**
 * <p>
 * 設定情報取得の共通処理。
 * </p>
 *
 * @author cC19360
 */
public abstract class PaymentLogicConfiguration extends
    PaymentLogicTerminalFunction {

    /** エラーコードマップ。 */
    private HashMap<ErrorCodeMapKey, String> errorCodeMap = new HashMap<ErrorCodeMapKey, String>();

    /** エラーコードマップのキー。 */
    protected enum ErrorCodeMapKey {
        /** データベース関連のエラーが発生した場合. */
        ERR_DB_ERROR;
    }

    /** 端末エンティティ。 */
    private TerminalEntity terminalEntity = null;
    /** 端末分類エンティティ。 */
    private TerminalCategoryEntity terminalCategoryEntity = null;
    /** 契約企業エンティティ。 */
    private ClientCompanyEntity clientCompanyEntity = null;
    /** 店舗エンティティ。 */
    private StoreEntity storeEntity = null;
    /** 所属エンティティ。 */
    private DepartmentEntity departmentEntity = null;
    /** クレジット端末. */
    private CreditTerminalEntity creditTerminalEntity = null;
    /** 銀聯端末. */
    private GinrenTerminalEntity ginrenTerminalEntity = null;
    /** ハウスプリペイド端末. */
    private HousePrepaidTerminalEntity housePrepaidTerminalEntity = null;
    /** ハウスポイント端末. */
    private HousePointTerminalEntity housePointTerminalEntity = null;
    /** Ponta端末. */
    private PontaTerminalEntity pontaTerminalEntity = null;
    /** 楽天ポイント端末. */
    private RkPointTerminalEntity rkPointTerminalEntity = null;
    /** dポイント端末. */
    private DpointTerminalEntity dPointTerminalEntity = null;
    /** 決済手段. */
    private List<Integer> paymentWay = null;


    /**<p>コンストラクタ。</p>
     *
     * @param databaseSession データベースセッション
     */
    public PaymentLogicConfiguration(DatabaseSession databaseSession) {
        super(databaseSession);
        // 設定情報取得のエラーコードを定義
        getErrorCodeMap().put(ErrorCodeMapKey.ERR_DB_ERROR,
            PaymentErrorCode.DealOut.ERR_CONFIGURATION_DB_ERROR);
    }

    /**
     * 設定情報取得の共通ロジック。
     */
    @Override
    protected PaymentResponse executeLogic(PaymentRequest paymentRequest, PaymentResponse paymentResponse)
        throws PaymentException {

        try {

            // 決済レスポンスの生成
            creatPaymentResponse(paymentRequest,  paymentResponse);

            return paymentResponse;

        } catch (PaymentException e) {
            throw e;
        } catch (HibernateException e) {
            throw new PaymentException(errorCodeMap.get(ErrorCodeMapKey.ERR_DB_ERROR), e);
        }

    }

    /**
     * <p>
     * 端末識別番号(TID)を条件に端末データ、および決済手段UIDを問い合わせる。
     * </p>
     *
     * @param value 端末識別番号(TID)
     * @throws PaymentException 端末の取得に失敗した場合
     */
    @Override
    protected void findTerminalByTerminalId(String terminalId) throws PaymentException {

        TerminalDao dao = new TerminalDao(getCommonSession());
        Object[] result = dao.findTerminalByTerminalIdGetConfiguration(terminalId);
        paymentWay = dao.findPaymentWayUidByTerminalId(terminalId);

        if (result == null) {
            throw new PaymentException(errorCodeMap.get(ErrorCodeMapKey.ERR_DB_ERROR));
        } else if (paymentWay == null) {
            throw new PaymentException(errorCodeMap.get(ErrorCodeMapKey.ERR_DB_ERROR));
        }

        terminalEntity             = (TerminalEntity)             result[0];
        clientCompanyEntity        = (ClientCompanyEntity)        result[1];
        creditTerminalEntity       = (CreditTerminalEntity)       result[2];
        ginrenTerminalEntity       = (GinrenTerminalEntity)       result[3];
        housePrepaidTerminalEntity = (HousePrepaidTerminalEntity) result[4];
        housePointTerminalEntity   = (HousePointTerminalEntity)   result[5];
        pontaTerminalEntity        = (PontaTerminalEntity)        result[6];
        terminalCategoryEntity     = (TerminalCategoryEntity)     result[7];
        storeEntity                = (StoreEntity)                result[8];
        departmentEntity           = (DepartmentEntity)           result[9];
        rkPointTerminalEntity = (RkPointTerminalEntity)           result[10];
        dPointTerminalEntity = (DpointTerminalEntity)           result[11];

    }

    /**<p>設定ファイルの値を取得する。</p>
     * @return propertyMap
    */
    protected abstract Map<String, String> getApplicationPropreties();

    /**<p>決済共通レスポンスを生成する。</p>
     *
     * @param paymentRequest 決済共通リクエスト
     * @param paymentResponse 決済共通レスポンス
     * @return 決済共通レスポンス
     * @throws PaymentException 決済サービスエラー
     */
    public abstract PaymentResponse creatPaymentResponse(PaymentRequest paymentRequest,
        PaymentResponse paymentResponse) throws PaymentException;

    /**<p>クレジット利用フラグを判定する。</p>
    *
    * @param baseTime 現在時刻
    * @return true：使用  false：未使用
    */
    protected boolean isCreditTerminalUseFlg(String baseTime) {

        boolean creditUseFlg = false;

        // クレジット利用フラグ
        try {
            if (getTerminalEntity().getCreditTerminalEntity() != null
                && getPaymentWay().contains(PaymentWay.CREDIT.getUid())
                && checkTerminalUseDate(getTerminalEntity().getCreditTerminalEntity().getUseStartDay(),
                    getTerminalEntity().getCreditTerminalEntity().getUseEndDay(), baseTime)
                    && getTerminalEntity().getCreditTerminalEntity().getRemovedUid()
                    == RemovedUid.NOT_REMOVE.getUid())  {
               // 使用
                creditUseFlg = true;
            }
        } catch (ObjectNotFoundException e) {
           // 論理削除されている場合ObjectNotFoundExceptionが発生するので未使用とする
        }
        return creditUseFlg;
    }

    /**<p>銀聯利用フラグを判定する。</p>
    *
    * @param baseTime 現在時刻
    * @return true：使用  false：未使用
    */
    protected boolean isGinrenTerminalUseFlg(String baseTime) {

        boolean ginrenUseFlg = false;

        // 銀聯利用フラグ
        try {
            if (getTerminalEntity().getGinrenTerminalEntity() != null
                && getPaymentWay().contains(PaymentWay.GINREN.getUid())
                 && checkTerminalUseDate(getTerminalEntity().getGinrenTerminalEntity().getUseStartDay(),
                getTerminalEntity().getGinrenTerminalEntity().getUseEndDay(), baseTime)
                && getTerminalEntity().getGinrenTerminalEntity().getRemovedUid()
                     == RemovedUid.NOT_REMOVE.getUid())  {
                // 使用
                ginrenUseFlg = true;
            }
        } catch (ObjectNotFoundException e) {
            // 論理削除されている場合ObjectNotFoundExceptionが発生するので未使用とする
        }
        return ginrenUseFlg;
    }

    /**<p>ハウスプリペイド利用フラグを判定する。</p>
    *
    * @param baseTime 現在時刻
    * @return true：使用  false：未使用
    */
    protected boolean isHousePrepaidTerminalUseFlg(String baseTime) {

        boolean housePrepaidUseFlg = false;

        // ハウスプリペイド利用フラグ
        try {
            if (getTerminalEntity().getHousePrepaidTerminalEntity() != null
                && getPaymentWay().contains(PaymentWay.HOUSE_PREPAID.getUid())
                 && checkTerminalUseDate(getTerminalEntity().getHousePrepaidTerminalEntity().getUseStartDay(),
                getTerminalEntity().getHousePrepaidTerminalEntity().getUseEndDay(), baseTime)
                && getTerminalEntity().getHousePrepaidTerminalEntity().getRemovedUid()
                     == RemovedUid.NOT_REMOVE.getUid())  {
                // 使用
                housePrepaidUseFlg = true;
            }
        } catch (ObjectNotFoundException e) {
            // 論理削除されている場合ObjectNotFoundExceptionが発生するので未使用とする
        }
        return housePrepaidUseFlg;
    }

    /**<p>ハウスポイント利用フラグを判定する。</p>
    *
    * @param baseTime 現在時刻
    * @return true：使用  false：未使用
    */
    protected boolean isHousePointTerminalUseFlg(String baseTime) {

        boolean housePointUseFlg = false;

        // ハウスポイント利用フラグ
        try {
            if (getTerminalEntity().getHousePrepaidTerminalEntity() != null
                && getPaymentWay().contains(PaymentWay.HOUSE_POINT.getUid())
                &&  checkTerminalUseDate(getTerminalEntity().getHousePointTerminalEntity().getUseStartDay(),
                getTerminalEntity().getHousePointTerminalEntity().getUseEndDay(), baseTime)
                && getTerminalEntity().getHousePointTerminalEntity().getRemovedUid()
                     == RemovedUid.NOT_REMOVE.getUid())  {
                // 使用
                housePointUseFlg = true;
            }
        } catch (ObjectNotFoundException e) {
            // 論理削除されている場合ObjectNotFoundExceptionが発生するので未使用とする
        }
        return housePointUseFlg;
    }

    /**<p>ponta利用フラグを判定する。</p>
    *
    * @param baseTime 現在時刻
    * @return true：使用  false：未使用
    */
    protected boolean isPontaTerminalUseFlg(String baseTime) {

        boolean pontaUseFlg = false;

        // ponta利用フラグ
        try {
            if (getTerminalEntity().getPontaTerminalEntity() != null
                && getPaymentWay().contains(PaymentWay.PONTA.getUid())
                &&  checkTerminalUseDate(getTerminalEntity().getPontaTerminalEntity().getUseStartDay(),
                getTerminalEntity().getPontaTerminalEntity().getUseEndDay(), baseTime)
                && getTerminalEntity().getPontaTerminalEntity().getRemovedUid()
                     == RemovedUid.NOT_REMOVE.getUid())  {
                // 使用
                pontaUseFlg = true;
            }
        } catch (ObjectNotFoundException e) {
            // 論理削除されている場合ObjectNotFoundExceptionが発生するので未使用とする
        }
        return pontaUseFlg;
    }

    /**<p>楽天ポイント利用フラグを判定する。</p>
    *
    * @param baseTime 現在時刻
    * @return true：使用  false：未使用
    */
    protected boolean isRakutenPointTerminalUseFlg(String baseTime) {

        boolean rakutenPointUseFlg = false;

        // 楽天ポイント利用フラグ
        try {
            if (getTerminalEntity().getRkPointTerminalEntity() != null
                && getPaymentWay().contains(PaymentWay.RAKUTEN_POINT.getUid())
                &&  checkTerminalUseDate(getTerminalEntity().getRkPointTerminalEntity().getUseStartDay(),
                getTerminalEntity().getRkPointTerminalEntity().getUseEndDay(), baseTime)
                && getTerminalEntity().getRkPointTerminalEntity().getRemovedUid()
                     == RemovedUid.NOT_REMOVE.getUid())  {
                // 使用
                rakutenPointUseFlg = true;
            }
        } catch (ObjectNotFoundException e) {
            // 論理削除されている場合ObjectNotFoundExceptionが発生するので未使用とする
        }
        return rakutenPointUseFlg;
    }

    /**<p>dポイント利用フラグを判定する。</p>
    *
    * @param baseTime 現在時刻
    * @return true：使用  false：未使用
    */
    protected boolean isDpointTerminalUseFlg(String baseTime) {

        boolean dPointUseFlg = false;

        // dポイント利用フラグ
        try {
            if (getTerminalEntity().getdPointTerminalEntity() != null
                && getPaymentWay().contains(PaymentWay.DPOINT_POINT.getUid())
                &&  checkTerminalUseDate(getTerminalEntity().getdPointTerminalEntity().getUseStartDay(),
                getTerminalEntity().getdPointTerminalEntity().getUseEndDay(), baseTime)
                && getTerminalEntity().getdPointTerminalEntity().getRemovedUid()
                     == RemovedUid.NOT_REMOVE.getUid())  {
                // 使用
                dPointUseFlg = true;
            }
        } catch (ObjectNotFoundException e) {
            // 論理削除されている場合ObjectNotFoundExceptionが発生するので未使用とする
        }
        return dPointUseFlg;
    }

    /**
     * <p>
     * 利用期間をチェックする。
     * </p>
     *
     * @param start 利用開始日
     * @param end  利用終了日
     * @param baseTime 現在時刻
     * @return true：有効、false：無効
     */
    protected boolean checkTerminalUseDate(Date start, Date end, String baseTime) {
        Date base = DateUtility.convertYYYYMMDDToDate(baseTime.substring(0, 8));
        // start < base かつ、(end > base または end == null)
        if (start.compareTo(base) == -1
            &&  (end == null  || end.compareTo(base) == 1)) {
            return true;
        }
        return false;
    }

    /**<p>
     * 決済サービス定数定義クラスの汎用フラグ値の反転処理。
     * true:1 → true:0
     * fauls:0 → fauls:1
     * </p>
     *
     * @param terminalUseFlg 端末利用フラグ
     * @return 反転したフラグ値
     */
    protected String reverseFlagProc(boolean terminalUseFlg) {
        if (terminalUseFlg) {
            return PaymentConst.Common.FLG_OFF;
        } else {
            return PaymentConst.Common.FLG_ON;
        }
    }

    /**<p>
     * IPアドレスをセグメント毎に0埋めし、3桁の値を結合する。
     * </p>
     *
     * @param ipAddress ソケットサーバーIPアドレス
     * @throws PaymentException 決済サービスエラー
     * @return bondipAddress IPアドレスの結合値
     */
    protected String ipAddressSplit(String ipAddress) throws PaymentException {
        String[] ipAddressSplit = ipAddress.split("\\.", 0);
        String buriedIpAddress = null;
        StringBuilder buf = new StringBuilder();
        for (String str : ipAddressSplit) {
            buriedIpAddress = String.format("%3s", str).replace(" ", "0");
            buf.append(buriedIpAddress);
        }
        String bondipAddress = buf.toString();
        return bondipAddress;
    }



    /**
     * 端末エンティティ。を取得します。
     * @return 端末エンティティ。
     */
    protected TerminalEntity getTerminalEntity() {
        return terminalEntity;
    }

    /**
     * 端末分類エンティティ。を取得します。
     * @return 端末分類エンティティ。
     */
    protected TerminalCategoryEntity getTerminalCategoryEntity() {
        return terminalCategoryEntity;
    }

    /**
     * 契約企業エンティティ。を取得します。
     * @return 契約企業エンティティ。
     */
    protected ClientCompanyEntity getClientCompanyEntity() {
        return clientCompanyEntity;
    }

    /**
     * 店舗エンティティ。を取得します。
     * @return 店舗エンティティ。
     */
    protected StoreEntity getStoreEntity() {
        return storeEntity;
    }

    /**
     * 所属エンティティ。を取得します。
     * @return 所属エンティティ。
     */
    protected DepartmentEntity getDepartmentEntity() {
        return departmentEntity;
    }

    /**
     * クレジット端末.を取得します。
     * @return クレジット端末.
     */
    protected CreditTerminalEntity getCreditTerminalEntity() {
        return creditTerminalEntity;
    }

    /**
     * 銀聯端末.を取得します。
     * @return 銀聯端末.
     */
    protected GinrenTerminalEntity getGinrenTerminalEntity() {
        return ginrenTerminalEntity;
    }

    /**
     * ハウスプリペイド端末.を取得します。
     * @return ハウスプリペイド端末.
     */
    protected HousePrepaidTerminalEntity getHousePrepaidTerminalEntity() {
        return housePrepaidTerminalEntity;
    }

    /**
     * ハウスポイント端末.を取得します。
     * @return ハウスポイント端末.
     */
    protected HousePointTerminalEntity getHousePointTerminalEntity() {
        return housePointTerminalEntity;
    }

    /**
     * Ponta端末.を取得します。
     * @return Ponta端末.
     */
    protected PontaTerminalEntity getPontaTerminalEntity() {
        return pontaTerminalEntity;
    }

    /**
     * 楽天ポイント端末.を取得します。
     * @return 楽天ポイント端末.
     */
    public RkPointTerminalEntity getRkPointTerminalEntity() {
        return rkPointTerminalEntity;
    }

    /**
     * dポイント端末.を取得します。
     * @return dポイント端末.
     */
    public DpointTerminalEntity getdPointTerminalEntity() {
        return dPointTerminalEntity;
    }

    /**
     * 決済手段.を取得します。
     * @return 決済手段.
     */
    public List<Integer> getPaymentWay() {
        return paymentWay;
    }

    /**
     * エラーコードマップ。を取得します。
     * @return エラーコードマップ。
     */
    protected HashMap<ErrorCodeMapKey, String> getErrorCodeMap() {
        return errorCodeMap;
    }

    /**
     * エラーコードマップ。を設定します。
     * @param errorCodeMap エラーコードマップ。
     */
    protected void setErrorCodeMap(HashMap<ErrorCodeMapKey, String> errorCodeMap) {
        this.errorCodeMap = errorCodeMap;
    }

}

package jp.co.dnp.pssgw.payment.gw;

import java.util.HashMap;
import java.util.LinkedHashMap;
import java.util.Map;
import java.util.Set;

import org.apache.commons.codec.DecoderException;
import org.apache.commons.codec.binary.Hex;

/**
 * 決済共通レスポンス。
 *
 * @author d317450
 */
public final class PaymentResponse {

    /**
     * レスポンスパラメータ。
     */
    private Map<String, String> param = new LinkedHashMap<>();

    /**
     * <p>
     * コンストラクタ。
     * </p>
     *
     * @author d317450
     *
     */
    public PaymentResponse() {
        // Nothing to do...
    }

    /**
     * <p>
     * コンストラクタ。
     * </p>
     *
     * @author d317450
     *
     * @param key 初期値としてセットするキー
     * @param value 初期値としてセットする値
     */
    public PaymentResponse(PaymentResponse.Key key, String value) {
        putValue(key, value);
    }

    /**
     * <p>
     * 決済共通レスポンスパラメータキー。
     * </p>
     *
     * @author d317450
     */
    public interface Key {
        /**
         * <p>
         * キー名を取得する。
         * </p>
         *
         * @author d317450
         *
         * @return キー名
         */
        String name();
    }

    /**
     * <p>
     * 決済共通レスポンスパラメータのキー。
     * </p>
     *
     * @author d317450
     */
    public static class Keys {

        /**
         * <p>
         * 決済共通レスポンスパラメータ名定義。
         * </p>
         *
         * @author d317450
         */
        public static class Common implements PaymentResponse.Key {
            /** キー名→列挙値マップ。 */
            static final Map<String, PaymentResponse.Key> COMMON_KEY_MAP = new HashMap<>();

            /*
             * 決済レスポンスパラメータ名
             * （「変数アクセスの定義順序が間違っています。」とCheckStyleの警告が出るが、
             * XXXXX_KEY_MAPより下に書かないと正しく動作しないので修正しない。）
             */
            /** 決済種別コード。 */
            public static final Key PAYMENT_TYPE = commonKey("PAYMENTTYPE");

            /** 決済手段コード。 */
            public static final Key PAYMENT_MEANS = commonKey("PAYMENTMEANS");

            /** 操作種別コード。 */
            public static final Key OPERATION_TYPE = commonKey("OPERATIONTYPE");

            /** 端末識別番号(TID)。 */
            public static final Key TERMINAL_ID = commonKey("TERMINALID");

            /** レジクーポン企画番号1。 */
            public static final Key COUPONNO1 = commonKey("COUPONNO1");

            /** レジクーポン企画番号2。 */
            public static final Key COUPONNO2 = commonKey("COUPONNO2");

            /** レジクーポン企画番号3。 */
            public static final Key COUPONNO3 = commonKey("COUPONNO3");

            /** レジクーポン企画番号4。 */
            public static final Key COUPONNO4 = commonKey("COUPONNO4");

            /** レジクーポン企画番号5。 */
            public static final Key COUPONNO5 = commonKey("COUPONNO5");

            /** レジクーポン企画番号6。 */
            public static final Key COUPONNO6 = commonKey("COUPONNO6");

            /** レジクーポン企画番号7。 */
            public static final Key COUPONNO7 = commonKey("COUPONNO7");

            /** レジクーポン企画番号8。 */
            public static final Key COUPONNO8 = commonKey("COUPONNO8");

            /** レジクーポン企画番号9。 */
            public static final Key COUPONNO9 = commonKey("COUPONNO9");

            /** レジクーポン企画番号10。 */
            public static final Key COUPONNO10 = commonKey("COUPONNO10");

            /** レジクーポンURL1。 */
            public static final Key COUPONURL1 = commonKey("COUPONURL1");

            /** レジクーポンURL2。 */
            public static final Key COUPONURL2 = commonKey("COUPONURL2");

            /** レジクーポンURL3。 */
            public static final Key COUPONURL3 = commonKey("COUPONURL3");

            /** レジクーポンURL4。 */
            public static final Key COUPONURL4 = commonKey("COUPONURL4");

            /** レジクーポンURL5。 */
            public static final Key COUPONURL5 = commonKey("COUPONURL5");

            /** レジクーポンURL6。 */
            public static final Key COUPONURL6 = commonKey("COUPONURL6");

            /** レジクーポンURL7。 */
            public static final Key COUPONURL7 = commonKey("COUPONURL7");

            /** レジクーポンURL8。 */
            public static final Key COUPONURL8 = commonKey("COUPONURL8");

            /** レジクーポンURL9。 */
            public static final Key COUPONURL9 = commonKey("COUPONURL9");

            /** レジクーポンURL10。 */
            public static final Key COUPONURL10 = commonKey("COUPONURL10");

            /** レジクーポン発行フラグ。 */
            public static final Key COUPONFLAG = commonKey("COUPONFLAG");

            /** キー名。 */
            private final String text;

            /**
             * <p>
             * privateコンストラクタ。
             * </p>
             *
             * @author d317450
             *
             * @param text キー名
             */
            private Common(final String text) {
                this.text = text;
            }

            /**
             * <p>
             * キー名を取得する。
             * </p>
             *
             * @author d317450
             *
             * @return キー名
             */
            @Override
            public String name() {
                return this.text;
            }

            /**
             * <p>
             * 決済共通レスポンスからすべてのレスポンスをMapで取得する。
             * </p>
             *
             * @author d317450
             *
             * @param keyMap キー名→列挙値マップ
             * @param paymentResponse 決済共通レスポンス
             * @return レスポンスマップ
             */
            protected static Map<PaymentResponse.Key, String> entry(Map<String, Key> keyMap,
                PaymentResponse paymentResponse) {
                if (paymentResponse == null) {
                    return null;
                }

                Map<PaymentResponse.Key, String> enrty = new LinkedHashMap<>();

                for (PaymentResponse.Key key : keyMap.values()) {
                    String value = paymentResponse.getValue(key);
                    if (value != null) {
                        enrty.put(key, value);
                    }
                }

                return enrty;
            }

            /**
             * <p>
             * Keyを生成する。
             * </p>
             *
             * @author d317450
             *
             * @param text キー名
             * @return Keyインスタンス
             */
            private static Common commonKey(String text) {
                // Key生成
                Common key = new Common(text);
                // Mapに追加する
                COMMON_KEY_MAP.put(key.name(), key);

                return key;
            }
        }

        /**
         * <p>
         * クレジット決済共通レスポンスパラメータ名定義。
         * </p>
         *
         * @author d317450
         */
        public static class Credit extends Common {
            /** キー名→列挙値マップ。 */
            private static final Map<String, PaymentResponse.Key> CREDIT_KEY_MAP = new HashMap<>(COMMON_KEY_MAP);

            // 対面用パラメータ
            /** 結果コード。 */
            public static final Key IDENTIFICATIONCODE = creditKey("IDENTIFICATIONCODE");

            /** センタ処理時刻。 */
            public static final Key CENTERPROCTIME = creditKey("CENTERPROCTIME");

            /** 被仕向会社コード。 */
            public static final Key INDCCOMPCODE = creditKey("INDCCOMPCODE");

            /** レシート印字用カード会社名。 */
            public static final Key RECEIPTCOMPANYNAME = creditKey("RECEIPTCOMPANYNAME");

            /** 会員番号。 */
            public static final Key CARDNO = creditKey("CARDNO");

            /** 取引金額。 */
            public static final Key AMOUNT = creditKey("AMOUNT");

            /** 有効期限。 */
            public static final Key EXPIRATIONDATE = creditKey("EXPIRATIONDATE");

            /** 収集日。 */
            public static final Key GATHERDATE = creditKey("GATHERDATE");

            /** 商品コード。 */
            public static final Key CMDTCODE = creditKey("CMDTCODE");

            /** POSデータコード。 */
            public static final Key POSDATACODE = creditKey("POSDATACODE");

            /** 加盟店業種コード。 */
            public static final Key MBRSTORETYPECODE = creditKey("MBRSTORETYPECODE");

            /** 加盟店会社コード。 */
            public static final Key MBRSTORECOMPCODE = creditKey("MBRSTORECOMPCODE");

            /** 精査日。 */
            public static final Key SCRTDATE = creditKey("SCRTDATE");

            /** 承認コード。 */
            public static final Key APPROVECODE = creditKey("APPROVECODE");

            /** 加盟店端末番号。 */
            public static final Key MBRSTORETERMNO = creditKey("MBRSTORETERMNO");

            /** 加盟店番号。 */
            public static final Key MBRSTORENO = creditKey("MBRSTORENO");

            /** 端末出力データ－カナ氏名フラグ。 */
            public static final Key TERMOUTPUTDATAKANANAMEFLAG = creditKey("TERMOUTPUTDATAKANANAMEFLAG");

            /** 端末出力データ－カナ氏名。 */
            public static final Key TERMOUTPUTDATAKANANAME = creditKey("TERMOUTPUTDATAKANANAME");

            /** 端末出力データ－メッセージフラグ。 */
            public static final Key TERMOUTPUTDATAMSGFLAG = creditKey("TERMOUTPUTDATAMSGFLAG");

            /** 端末出力データ－表示テキスト1行目。 */
            public static final Key TERMOUTPUTDATAEXPTXT1 = creditKey("TERMOUTPUTDATAEXPTXT1");

            /** 端末出力データ－表示テキスト2行目。 */
            public static final Key TERMOUTPUTDATAEXPTXT2 = creditKey("TERMOUTPUTDATAEXPTXT2");

            /** 端末出力データ－印字テキスト1行目。 */
            public static final Key TERMOUTPUTDATAPRTTXT1 = creditKey("TERMOUTPUTDATAPRTTXT1");

            /** 端末出力データ－印字テキスト2行目。 */
            public static final Key TERMOUTPUTDATAPRTTXT2 = creditKey("TERMOUTPUTDATAPRTTXT2");

            /** 端末出力データ－印字テキスト3行目。 */
            public static final Key TERMOUTPUTDATAPRTTXT3 = creditKey("TERMOUTPUTDATAPRTTXT3");

            /** 国内使用予約域－端末処理通番。 */
            public static final Key LOCALUSEDRESRVAREATERMPROCNO = creditKey("LOCALUSEDRESRVAREATERMPROCNO");

            /** 国内使用予約域－支払区分。 */
            public static final Key LOCALUSEDRESRVAREAPAYMODE = creditKey("LOCALUSEDRESRVAREAPAYMODE");

            /** 国内使用予約域－税・その他。 */
            public static final Key LOCALUSEDRESRVAREATAXOTHERS = creditKey("LOCALUSEDRESRVAREATAXOTHERS");

            /** 国内使用予約域－承認番号。 */
            public static final Key LOCALUSEDRESRVAREAAPPROVENO = creditKey("LOCALUSEDRESRVAREAAPPROVENO");

            /** 国内使用予約域－伝票番号。 */
            public static final Key LOCALUSEDRESRVAREASLIPNO = creditKey("LOCALUSEDRESRVAREASLIPNO");

            /** 国内使用予約域－分割回数。 */
            public static final Key LOCALUSEDRESRVAREAINSTALLCOUNT = creditKey("LOCALUSEDRESRVAREAINSTALLCOUNT");

            /** 国内使用予約域－支払開始月。 */
            public static final Key LOCALUSEDRESRVAREAPAYSTARTMONTH = creditKey("LOCALUSEDRESRVAREAPAYSTARTMONTH");

            /** 支払方法（ボーナス回数）。 */
            public static final Key BONUSTIMES = creditKey("BONUSTIMES");

            /** 支払方法（ボーナス月１）。 */
            public static final Key BONUSMONTH1 = creditKey("BONUSMONTH1");

            /** 支払方法（ボーナス月２）。 */
            public static final Key BONUSMONTH2 = creditKey("BONUSMONTH2");

            /** 支払方法（ボーナス月３）。 */
            public static final Key BONUSMONTH3 = creditKey("BONUSMONTH3");

            /** 支払方法（ボーナス月４）。 */
            public static final Key BONUSMONTH4 = creditKey("BONUSMONTH4");

            /** 支払方法（ボーナス月５）。 */
            public static final Key BONUSMONTH5 = creditKey("BONUSMONTH5");

            /** 支払方法（ボーナス月６）。 */
            public static final Key BONUSMONTH6 = creditKey("BONUSMONTH6");

            /** 支払方法（初回金額/分割金額１/ボーナス金額１）。 */
            public static final Key DIVIDEDAMOUNT1 = creditKey("DIVIDEDAMOUNT1");

            /** 支払方法（分割金額２/ボーナス金額２）。 */
            public static final Key DIVIDEDAMOUNT2 = creditKey("DIVIDEDAMOUNT2");

            /** 支払方法（分割金額３/ボーナス金額３）。 */
            public static final Key DIVIDEDAMOUNT3 = creditKey("DIVIDEDAMOUNT3");

            /** 支払方法（分割金額４/ボーナス金額４）。 */
            public static final Key DIVIDEDAMOUNT4 = creditKey("DIVIDEDAMOUNT4");

            /** 支払方法（分割金額５/ボーナス金額５）。 */
            public static final Key DIVIDEDAMOUNT5 = creditKey("DIVIDEDAMOUNT5");

            /** 支払方法（分割金額６/ボーナス金額６）。 */
            public static final Key DIVIDEDAMOUNT6 = creditKey("DIVIDEDAMOUNT6");

            /** 決済連動用ユニーク番号。 */
            public static final Key SETTLEMENTINTERLOCKINGUNIQUENO = creditKey("SETTLEMENTINTERLOCKINGUNIQUENO");

            /** ICカード関連データ長。 */
            public static final Key ICCARDDATASIZE = creditKey("ICCARDDATASIZE");

            /** ICカード関連データ。 */
            public static final Key ICCARDDATA = creditKey("ICCARDDATA");

            /** POS番号。 */
            public static final Key POSNO = creditKey("POSNO");

            /** POSレシート番号。 */
            public static final Key POSRECEIPTNO = creditKey("POSRECEIPTNO");

            /** 元取引日。 */
            public static final Key DEALDATECANCELED = creditKey("DEALDATECANCELED");

            /** 元端末識別番号(TID)。 */
            public static final Key TERMINALIDCANCELED = creditKey("TERMINALIDCANCELED");

            /** 予備。 */
            public static final Key OTHER = creditKey("OTHER");

            /** 現地取引日時。 */
            public static final Key LOCALDEALDATE = creditKey("LOCALDEALDATE");

            /** システムトレースオーディットナンバー。 */
            public static final Key SYSTEMSTRACEAUDITNUMBER = creditKey("SYSTEMSTRACEAUDITNUMBER");

            /** アクションコード。 */
            public static final Key ACTIONCD = creditKey("ACTIONCD");

            /** 国内レスポンスコード。 */
            public static final Key DOMESTICRESPONSECD = creditKey("DOMESTICRESPONSECD");

            // OrderLine互換パラメータ
            /** 店舗ID。 */
            public static final Key WEB_SHOPID = creditKey("SHOPID");

            /** 受注番号。 */
            public static final Key WEB_ORDERID = creditKey("ORDERID");

            /** 取引証明コード。 */
            public static final Key WEB_IDENT = creditKey("IDENT");

            /** 旧エラーコード。 */
            public static final Key WEB_ERRORCODE = creditKey("ERRCODE");

            /** 与信タイプ。 */
            public static final Key WEB_AUTHTYPE = creditKey("AUTHTYPE");

            /** 伝票番号。 */
            public static final Key WEB_SALENUM = creditKey("SALENUM");

            /** 注文番号。 */
            public static final Key WEB_LIDM = creditKey("LIDM");

            /** 承認番号。 */
            public static final Key WEB_CANAPPCOD = creditKey("CANAPPCOD");

            /** 加盟店契約社コード。 */
            public static final Key WEB_RECVCOCODE = creditKey("RECVCOCODE");

            /** 支払区分。 */
            public static final Key WEB_PAYMODE = creditKey("PAYMODE");

            /** 分割回数。 */
            public static final Key WEB_INSTALLCOUNT = creditKey("INSTALLCOUNT");

            /** カードID。 */
            public static final Key WEB_CARDID = creditKey("CARDID");

            /** カードホルダーID。 */
            public static final Key WEB_CARDHOLDERID = creditKey("CARDHOLDERID");

            /** 有効期限（月）。 */
            public static final Key WEB_CARDEXPIRY1 = creditKey("CARDEXPIRY1");

            /** 有効期限（年）。 */
            public static final Key WEB_CARDEXPIRY2 = creditKey("CARDEXPIRY2");

            /** カード番号(一部)。 */
            public static final Key WEB_MASKEDPAN = creditKey("MASKEDPAN");

            /** カード状態。 */
            public static final Key WEB_CARDSTATUS = creditKey("CARDSTATUS");

            /** エラーコード。 */
            public static final Key WEB_ERRORID = creditKey("ERRORID");

            /** 3-D ECI。 */
            public static final Key WEB_3D_ECI = creditKey("3D_ECI");

            /** 本人認証画面要求HTML。 */
            public static final Key WEB_ACSHTML = creditKey("ACSHTML");

            /** 最終取引更新日時。 */
            public static final Key WEB_MODIFYDATE = creditKey("MODIFYDATE");

            /** 取引状態。 */
            public static final Key WEB_STATECODE = creditKey("STATECODE");

            /** 最終取引操作。 */
            public static final Key WEB_OPECODE = creditKey("OPECODE");

            /** 最終取引操作結果。 */
            public static final Key WEB_RESULTCODE = creditKey("RESULTCODE");

            /** ステータス未確定フラグ。 */
            public static final Key WEB_UNSPECIFIED = creditKey("UNSPECIFIED");

            // カード支払方法参照
            /** 被仕向会社コード. */
            public static final Key INDCCOMP_CODE = creditKey("INDCCOMPCODE");
            /** レシート印字用カード会社名. */
            public static final Key RECEIPT_COMPANY_NAME = creditKey("RECEIPTCOMPANYNAME");
            /** KID. */
            public static final Key KID = creditKey("KID");
            /** 支払方法制御区分. */
            public static final Key PAYMENT_CONTROLL_TYPE = creditKey("PAYMENTCONTROLLTYPE");
            /** 支払方法1. */
            public static final Key PAYMENT_CODE1 = creditKey("PAYMENTCODE1");
            /** 上限金額1. */
            public static final Key LIMIT_CHECK_UPPER_AMOUNT1 = creditKey("LIMITCHECKUPPERAMOUNT1");
            /** 下限金額1. */
            public static final Key LIMIT_CHECK_LOWER_AMOUNT1 = creditKey("LIMITCHECKLOWERAMOUNT1");
            /** 支払方法2. */
            public static final Key PAYMENT_CODE2 = creditKey("PAYMENTCODE2");
            /** 上限金額2. */
            public static final Key LIMIT_CHECKU_PPERA_MOUNT2 = creditKey("LIMITCHECKUPPERAMOUNT2");
            /** 下限金額2. */
            public static final Key LIMIT_CHECK_LOWERA_MOUNT2 = creditKey("LIMITCHECKLOWERAMOUNT2");
            /** 支払方法3. */
            public static final Key PAYMENT_CODE3 = creditKey("PAYMENTCODE3");
            /** 上限金額3. */
            public static final Key LIMIT_CHECK_UPPER_AMOUNT3 = creditKey("LIMITCHECKUPPERAMOUNT3");
            /** 下限金額3. */
            public static final Key LIMIT_CHECK_LOWER_AMOUNT3 = creditKey("LIMITCHECKLOWERAMOUNT3");
            /** 支払方法4. */
            public static final Key PAYMENT_CODE4 = creditKey("PAYMENTCODE4");
            /** 上限金額4. */
            public static final Key LIMIT_CHECK_UPPER_AMOUNT4 = creditKey("LIMITCHECKUPPERAMOUNT4");
            /** 下限金額4. */
            public static final Key LIMIT_CHECK_LOWER_AMOUNT4 = creditKey("LIMITCHECKLOWERAMOUNT4");
            /** 支払方法5. */
            public static final Key PAYMENT_CODE5 = creditKey("PAYMENTCODE5");
            /** 上限金額5. */
            public static final Key LIMIT_CHECK_UPPER_AMOUNT5 = creditKey("LIMITCHECKUPPERAMOUNT5");
            /** 下限金額5. */
            public static final Key LIMIT_CHECK_LOWER_AMOUNT5 = creditKey("LIMITCHECKLOWERAMOUNT5");
            /** 分割支払可能回数制御区分. */
            public static final Key INSTALLMENT_CONTROLL_TYPE = creditKey("INSTALLMENTCONTROLLTYPE");
            /** 分割支払可能回数1. */
            public static final Key INSTALLMENTS_TIMES1 = creditKey("INSTALLMENTSTIMES1");
            /** 分割支払可能回数2. */
            public static final Key INSTALLMENTS_TIMES2 = creditKey("INSTALLMENTSTIMES2");
            /** 分割支払可能回数3. */
            public static final Key INSTALLMENTS_TIMES3 = creditKey("INSTALLMENTSTIMES3");
            /** 分割支払可能回数4. */
            public static final Key INSTALLMENTS_TIMES4 = creditKey("INSTALLMENTSTIMES4");
            /** 分割支払可能回数5. */
            public static final Key INSTALLMENTS_TIMES5 = creditKey("INSTALLMENTSTIMES5");
            /** 分割支払可能回数6. */
            public static final Key INSTALLMENTS_TIMES6 = creditKey("INSTALLMENTSTIMES6");
            /** 分割支払可能回数7. */
            public static final Key INSTALLMENTS_TIMES7 = creditKey("INSTALLMENTSTIMES7");
            /** 分割支払可能回数8. */
            public static final Key INSTALLMENTS_TIMES8 = creditKey("INSTALLMENTSTIMES8");
            /** 分割支払可能回数9. */
            public static final Key INSTALLMENTS_TIMES9 = creditKey("INSTALLMENTSTIMES9");
            /** 分割支払可能回数10. */
            public static final Key INSTALLMENTS_TIMES10 = creditKey("INSTALLMENTSTIMES10");
            /** 分割支払可能回数11. */
            public static final Key INSTALLMENTS_TIMES11 = creditKey("INSTALLMENTSTIMES11");
            /** 分割支払可能回数12. */
            public static final Key INSTALLMENTS_TIMES12 = creditKey("INSTALLMENTSTIMES12");
            /** 分割支払可能回数13. */
            public static final Key INSTALLMENTS_TIMES13 = creditKey("INSTALLMENTSTIMES13");
            /** 分割支払可能回数14. */
            public static final Key INSTALLMENTS_TIMES14 = creditKey("INSTALLMENTSTIMES14");
            /** 分割支払可能回数15. */
            public static final Key INSTALLMENTS_TIMES15 = creditKey("INSTALLMENTSTIMES15");
            /** 分割支払可能回数16. */
            public static final Key INSTALLMENTS_TIMES16 = creditKey("INSTALLMENTSTIMES16");
            /** 分割支払可能回数17. */
            public static final Key INSTALLMENTS_TIMES17 = creditKey("INSTALLMENTSTIMES17");
            /** 分割支払可能回数18. */
            public static final Key INSTALLMENTS_TIMES18 = creditKey("INSTALLMENTSTIMES18");
            /** 分割支払可能回数19. */
            public static final Key INSTALLMENTS_TIMES19 = creditKey("INSTALLMENTSTIMES19");
            /** 分割支払可能回数20. */
            public static final Key INSTALLMENTS_TIMES20 = creditKey("INSTALLMENTSTIMES20");
            /** ボーナス支払制御区分. */
            public static final Key BONUS_MONTH_CONTROLL_TYPE = creditKey("BONUSMONTHCONTROLLTYPE");
            /** 夏ボーナス支払月1. */
            public static final Key BONUS_MONTH_SUMMER1 = creditKey("BONUSMONTHSUMMER1");
            /** 夏ボーナス支払月2. */
            public static final Key BONUS_MONTH_SUMMER2 = creditKey("BONUSMONTHSUMMER2");
            /** 夏ボーナス支払月3. */
            public static final Key BONUS_MONTH_SUMMER3 = creditKey("BONUSMONTHSUMMER3");
            /** 夏ボーナス支払月4. */
            public static final Key BONUS_MONTH_SUMMER4 = creditKey("BONUSMONTHSUMMER4");
            /** 夏ボーナス支払月5. */
            public static final Key BONUS_MONTH_SUMMER5 = creditKey("BONUSMONTHSUMMER5");
            /** 夏ボーナス支払月6. */
            public static final Key BONUS_MONTH_SUMMER6 = creditKey("BONUSMONTHSUMMER6");
            /** 冬ボーナス支払月1. */
            public static final Key BONUS_MONTH_WINTER1 = creditKey("BONUSMONTHWINTER1");
            /** 冬ボーナス支払月2. */
            public static final Key BONUS_MONTH_WINTER2 = creditKey("BONUSMONTHWINTER2");
            /** 冬ボーナス支払月3. */
            public static final Key BONUS_MONTH_WINTER3 = creditKey("BONUSMONTHWINTER3");
            /** 冬ボーナス支払月4. */
            public static final Key BONUS_MONTH_WINTER4 = creditKey("BONUSMONTHWINTER4");
            /** 冬ボーナス支払月5. */
            public static final Key BONUS_MONTH_WINTER5 = creditKey("BONUSMONTHWINTER5");
            /** 冬ボーナス支払月6. */
            public static final Key BONUS_MONTH_WINTER6 = creditKey("BONUSMONTHWINTER6");
            /** ボーナス支払期間制御区分. */
            public static final Key BONUS_PERIOD_CONTROLL_TYPE = creditKey("BONUSPERIODCONTROLLTYPE");
            /** 夏ボーナス利用開始月日. */
            public static final Key BONUS_PERIOD_SUMMER_FROM_DATE = creditKey("BONUSPERIODSUMMERFROMDATE");
            /** 夏ボーナス利用終了月日. */
            public static final Key BONUS_PERIOD_SUMMER_TO_DATE = creditKey("BONUSPERIODSUMMERTODATE");
            /** 冬ボーナス利用開始月日. */
            public static final Key BONUS_PERIOD_WINTER_FROM_DATE = creditKey("BONUSPERIODWINTERFROMDATE");
            /** 冬ボーナス利用終了月日. */
            public static final Key BONUS_PERIOD_WINTER_TOD_ATE = creditKey("BONUSPERIODWINTERTODATE");
            /** ボーナス金額の繰返し/支払区分=25. */
            public static final Key PAYMENT_TYPE_25_REPEAT = creditKey("PAYMENTTYPE25REPEAT");
            /** ボーナス金額の繰返し/支払区分=34. */
            public static final Key PAYMENT_TYPE_34_REPEAT = creditKey("PAYMENTTYPE34REPEAT");
            /** 初回金額/下限値/支払区分=63. */
            public static final Key FIRST_LIMIT_AMOUNT = creditKey("FIRSTLIMITAMOUNT");
            /** ボーナス回数/上限値/支払区分=22. */
            public static final Key UPPER_LIMIT_NUMBER22 = creditKey("UPPERLIMITNUMBER22");
            /** ボーナス回数/上限値/支払区分=24. */
            public static final Key UPPER_LIMIT_NUMBER24 = creditKey("UPPERLIMITNUMBER24");
            /** ボーナス回数/上限値/支払区分=25. */
            public static final Key UPPER_LIMIT_NUMBER25 = creditKey("UPPERLIMITNUMBER25");
            /** ボーナス回数/上限値/支払区分=33. */
            public static final Key UPPER_LIMIT_NUMBER33 = creditKey("UPPERLIMITNUMBER33");
            /** ボーナス回数/上限値/支払区分=34. */
            public static final Key UPPER_LIMIT_NUMBER34 = creditKey("UPPERLIMITNUMBER34");
            /** 支払開始月/支払区分=31. */
            public static final Key PAYMENT_START_MONTH31 = creditKey("PAYMENTSTARTMONTH31");
            /** 支払開始月/支払区分=32. */
            public static final Key PAYMENT_START_MONTH32 = creditKey("PAYMENTSTARTMONTH32");
            /** 支払開始月/支払区分=33. */
            public static final Key PAYMENT_START_MONTH33 = creditKey("PAYMENTSTARTMONTH33");
            /** 支払開始月/支払区分=34. */
            public static final Key PAYMENT_START_MONTH34 = creditKey("PAYMENTSTARTMONTH34");
            /** 支払開始月/支払区分=61. */
            public static final Key PAYMENT_START_MONTH61 = creditKey("PAYMENTSTARTMONTH61");
            /** 支払開始月/支払区分=62. */
            public static final Key PAYMENT_START_MONTH62 = creditKey("PAYMENTSTARTMONTH62");
            /** 支払開始月/支払区分=63. */
            public static final Key PAYMENT_START_MONTH63 = creditKey("PAYMENTSTARTMONTH63");

            /** 支払方法（1～5）. */
            public static final Key PAYMENT_CODE = creditKey("PAYMENTCODE");
            /** 上限金額（1～5）. */
            public static final Key LIMIT_CHECK_UPPER_AMOUNT = creditKey("LIMITCHECKUPPERAMOUNT");
            /** 下限金額（1～5）. */
            public static final Key LIMIT_CHECK_LOWERA_MOUNT = creditKey("LIMITCHECKLOWERAMOUNT");
            /** 分割支払可能回数（1～20）. */
            public static final Key INSTALLMENTS_TIMES = creditKey("INSTALLMENTSTIMES");
            /** 夏ボーナス支払月（1～6）. */
            public static final Key BONUS_MONTH_SUMMER = creditKey("BONUSMONTHSUMMER");
            /** 冬ボーナス支払月（1～6）. */
            public static final Key BONUS_MONTH_WINTER = creditKey("BONUSMONTHWINTER");
            /** 支払方法（ボーナス月1～6）。 */
            public static final Key BONUSMONTH = creditKey("BONUSMONTH");
            /** 支払方法（分割金額1～6/ボーナス金額1～6）。 */
            public static final Key DIVIDEDAMOUNT = creditKey("DIVIDEDAMOUNT");


            /**
             * <p>
             * privateコンストラクタ。
             * </p>
             *
             * @author d317450
             *
             * @param text キー名
             */
            private Credit(final String text) {
                super(text);
            }

            /**
             * <p>
             * 決済共通レスポンスからすべてのレスポンスをMapで取得する。
             * </p>
             *
             * @author d317450
             *
             * @param paymentResponse 決済共通レスポンス
             * @return レスポンスマップ
             */
            public static Map<PaymentResponse.Key, String> entry(PaymentResponse paymentResponse) {
                return entry(CREDIT_KEY_MAP, paymentResponse);
            }

            /**
             * <p>
             * Keyを生成する。
             * </p>
             *
             * @author d317450
             *
             * @param text キー名
             * @return Keyインスタンス
             */
            private static Credit creditKey(String text) {
                // Key生成
                Credit key = new Credit(text);
                // Mapに追加する
                CREDIT_KEY_MAP.put(key.name(), key);

                return key;
            }
        }

        /**
         * <p>
         * プリペイド決済共通レスポンスパラメータ名定義。
         * </p>
         *
         * @author d317450
         */
        public static class Prepaid extends Common {
            /** キー名→列挙値マップ。 */
            private static final Map<String, PaymentResponse.Key> PREPAID_KEY_MAP = new HashMap<>(COMMON_KEY_MAP);

            /*
             * プリペイド決済レスポンスパラメータ名
             * （「変数アクセスの定義順序が間違っています。」とCheckStyleの警告が出るが、
             * XXXXX_KEY_MAPより下に書かないと正しく動作しないので修正しない。）
             */
            /** センタ処理時刻。 */
            public static final Key CENTER_PROCESSING_TIME = prepaidKey("CENTERPROCESSINGTIME");

            /** 伝票番号。 */
            public static final Key SLIP_NO = prepaidKey("SLIPNO");

            /** バリューカードID。 */
            public static final Key VALUE_CARD_ID = prepaidKey("VALUECARDID");

            /** 結果コード。 */
            public static final Key RESULT_CODE = prepaidKey("RESULTCODE");

            /** バリュー額。 */
            public static final Key VALUE = prepaidKey("VALUE");

            /** バリュータイプ。 */
            public static final Key VALUE_TYPE = prepaidKey("VALUETYPE");

            /** 取引前バリュー残高符号。 */
            public static final Key PREVIOUS_BALANCE_TOTAL_SIGN = prepaidKey("PREVIOUSBALANCETOTALSIGN");

            /** 取引前バリュー残高。 */
            public static final Key PREVIOUS_BALANCE_TOTAL = prepaidKey("PREVIOUSBALANCETOTAL");

            /** バリュー残高符号。 */
            public static final Key BALANCE_TOTAL_SIGN = prepaidKey("BALANCETOTALSIGN");

            /** バリュー残高。 */
            public static final Key BALANCE_TOTAL = prepaidKey("BALANCETOTAL");

            /** ハウスプリペイド取引番号（dealNo）。 */
            public static final Key DEAL_NO = prepaidKey("DEALNO");

            /** シーケンスNo.(seqNo)。 */
            public static final Key SEQ_NO = prepaidKey("SEQNO");

            /** 基本バリュー残高符号。 */
            public static final Key BALANCE_BASIC_SIGN = prepaidKey("BALANCEBASICSIGN");

            /** 基本バリュー残高(balanceBasic)。 */
            public static final Key BALANCE_BASIC = prepaidKey("BALANCEBASIC");

            /** ボーナスバリュー残高符号。 */
            public static final Key BALANCE_BONUS_SIGN = prepaidKey("BALANCEBONUSSIGN");

            /** ボーナスバリュー残高(balanceBonus)。 */
            public static final Key BALANCE_BONUS = prepaidKey("BALANCEBONUS");

            /** 基本バリュー有効期限(expireDateBasic)。 */
            public static final Key EXPIRE_DATE_BASIC = prepaidKey("EXPIREDATEBASIC");

            /** ボーナスバリュー有効期限(expireDateBonus)。 */
            public static final Key EXPIRE_DATE_BONUS = prepaidKey("EXPIREDATEBONUS");

            /** 入金限度額(valueDepositMax)。 */
            public static final Key VALUE_DEPOSIT_MAX = prepaidKey("VALUEDEPOSITMAX");

            /** 利用ボーナスバリュー額(bonusWithdraw)。 */
            public static final Key BONUS_WITH_DRAW = prepaidKey("BONUSWITHDRAW");

            /** 付与ボーナスバリュー額(bonusGiven)。 */
            public static final Key BONUS_GIVEN = prepaidKey("BONUSGIVEN");

            /** クーポンバリュー残高符号。 */
            public static final Key BALANCE_COUPON_SIGN = prepaidKey("BALANCECOUPONSIGN");

            /** クーポンバリュー残高(balanceCoupon)。 */
            public static final Key BALANCE_COUPON = prepaidKey("BALANCECOUPON");

            /** クーポンバリュー有効期限(expireDateCoupon)。 */
            public static final Key EXPIRE_DATE_COUPON = prepaidKey("EXPIREDATECOUPON");

            /** 利用クーポンバリュー額(couponWithdraw)。 */
            public static final Key COUPON_WITH_DRAW = prepaidKey("COUPONWITHDRAW");

            /** ポイント残高符号。 */
            public static final Key BALANCE_POINT_SIGN = prepaidKey("BALANCEPOINTSIGN");

            /** ポイント残高(balancePoint)。 */
            public static final Key BALANCE_POINT = prepaidKey("BALANCEPOINT");

            /** ポイント有効期限(expireDatePoint)。 */
            public static final Key EXPIRE_DATE_POINT = prepaidKey("EXPIREDATEPOINT");

            /** 付与クーポンバリュー額。 */
            public static final Key POINT_GIVEN_SIGN = prepaidKey("POINTGIVENSIGN");

            /** 付与ポイント額(pointGiven)。 */
            public static final Key POINT_GIVEN = prepaidKey("POINTGIVEN");

            /** ポイント入金限度額(pointDepositMax)。 */
            public static final Key POINT_DEPOSIT_MAX = prepaidKey("POINTDEPOSITMAX");

            /** 利用ポイント額(pointWithdraw)。 */
            public static final Key POINT_WITH_DRAW = prepaidKey("POINTWITHDRAW");

            /** ポイント倍率。 */
            public static final Key POINT_MAGNIFICATION = prepaidKey("POINTMAGNIFICATION");

            /** ボーナスポイント数。 */
            public static final Key BONUS_POINT = prepaidKey("BONUSPOINT");

            /** 今回ポイント合計。 */
            public static final Key POINT_TOTAL = prepaidKey("POINTTOTAL");

            /** 引換券発行単位。 */
            public static final Key COUPON_ISSUE_UNIT = prepaidKey("COUPONISSUEUNIT");

            /** 引換券発行枚数。 */
            public static final Key COUPON_ISSUE_NUMBER = prepaidKey("COUPONISSUENUMBER");

            /** 会員氏名（漢字）。 */
            public static final Key MEMBER_NAME_KANJI = prepaidKey("MEMBERNAMEKANJI");

            /** 会員氏名（カナ） 。 */
            public static final Key MEMBER_NAME_KANA = prepaidKey("MEMBERNAMEKANA");

            /** 印字メッセージ1。 */
            public static final Key PRINT_MESSAGE_1 = prepaidKey("PRINTMESSAGE1");

            /** 印字メッセージ2。 */
            public static final Key PRINT_MESSAGE_2 = prepaidKey("PRINTMESSAGE2");

            /** 印字メッセージ3。 */
            public static final Key PRINT_MESSAGE_3 = prepaidKey("PRINTMESSAGE3");

            /** 印字メッセージ4。 */
            public static final Key PRINT_MESSAGE_4 = prepaidKey("PRINTMESSAGE4");

            /** ポイントセンタ使用域1。 */
            public static final Key POINT_CENTER_USE_AREA_1 = prepaidKey("POINTCENTERUSEAREA1");

            /** ポイントセンタ使用域2。 */
            public static final Key POINT_CENTER_USE_AREA_2 = prepaidKey("POINTCENTERUSEAREA2");

            /** 端末送信時刻。 */
            public static final Key TRADEDATE = prepaidKey("TRADEDATE");

            /** カード番号。 */
            public static final Key CARD_NO = prepaidKey("CARDNO");

            /** 移行先カード番号。 */
            public static final Key NEW_CARD_NO = prepaidKey("NEWCARDNO");

            /** カードステイタス。 */
            public static final Key CARD_STATUS = prepaidKey("CARDSTATUS");

            /** カードステイタスサブ。 */
            public static final Key CARD_STATUS_SUB = prepaidKey("CARDSTATUSSUB");

            /** 予備欄。 */
            public static final Key OTHER_1 = prepaidKey("OTHER1");

            /** 予備欄2
             * 。 */
            public static final Key OTHER_2 = prepaidKey("OTHER2");

            /**
             * <p>
             * privateコンストラクタ。
             * </p>
             *
             * @author d317450
             *
             * @param text キー名
             */
            private Prepaid(final String text) {
                super(text);
            }

            /**
             * <p>
             * 決済共通レスポンスからすべてのレスポンスをMapで取得する。
             * </p>
             *
             * @author d317450
             *
             * @param paymentResponse 決済共通レスポンス
             * @return レスポンスマップ
             */
            public static Map<PaymentResponse.Key, String> entry(PaymentResponse paymentResponse) {
                return entry(PREPAID_KEY_MAP, paymentResponse);
            }

            /**
             * <p>
             * Keyを生成する。
             * </p>
             *
             * @author d317450
             *
             * @param text キー名
             * @return Keyインスタンス
             */
            private static Prepaid prepaidKey(String text) {
                // Key生成
                Prepaid key = new Prepaid(text);
                // Mapに追加する
                PREPAID_KEY_MAP.put(key.name(), key);

                return key;
            }
        }

        /**
         * <p>
         * ポイント決済共通レスポンスパラメータ名定義。
         * </p>
         *
         * @author d317450
         */
        public static class Point extends Common {
            /** キー名→列挙値マップ。 */
            private static final Map<String, PaymentResponse.Key> POINT_KEY_MAP = new HashMap<>(COMMON_KEY_MAP);

            /*
             * ポイント決済レスポンスパラメータ名
             * （「変数アクセスの定義順序が間違っています。」とCheckStyleの警告が出るが、
             * XXXXX_KEY_MAPより下に書かないと正しく動作しないので修正しない。）
             */
            /** 結果コード。 */
            public static final Key RESULT_CODE = pointKey("RESULTCODE");

            /** センタ処理時刻。 */
            public static final Key CENTER_PROCESSING_TIME = pointKey("CENTERPROCESSINGTIME");

            /** ポイントカードID。 */
            public static final Key POINT_CARD_ID = pointKey("POINTCARDID");

            /** 伝票番号。 */
            public static final Key SLIP_NO = pointKey("SLIPNO");

            /** 現地取引日時。 */
            public static final Key LOCAL_DEAL_DATE = pointKey("LOCALDEALDATE");

            /** 元伝票番号。 */
            public static final Key SLIP_NO_CANCELED = pointKey("SLIPNOCANCELED");

            /** 要求取消種別。 */
            public static final Key REQUEST_CANCELLATION_TYPE = pointKey("REQUESTCANCELLATIONTYPE");

            /** ポイント数。 */
            public static final Key POINT = pointKey("POINT");

            /** 基本処理ポイント数。 */
            public static final Key ORIGINAL_POINT = pointKey("ORIGINALPOINT");

            /** 取引前ポイント残高。 */
            public static final Key PREVIOUS_POINT_BALANCE = pointKey("PREVIOUSPOINTBALANCE");

            /** ポイント残高。 */
            public static final Key POINT_BALANCE = pointKey("POINTBALANCE");

            /** 失効ポイント数1。 */
            public static final Key LAPSE_POINT_1 = pointKey("LAPSEPOINT1");

            /** ポイント有効期限1。 */
            public static final Key POINT_EXPIRY_1 = pointKey("POINTEXPIRY1");

            /** 失効ポイント数2。 */
            public static final Key LAPSE_POINT_2 = pointKey("LAPSEPOINT2");

            /** ポイント有効期限2。 */
            public static final Key POINT_EXPIRY_2 = pointKey("POINTEXPIRY2");

            // サービス事業者独自項目（VT）
            /** 取引前ポイント残高符号。 */
            public static final Key PREVIOUS_POINT_BALANCE_SIGN = pointKey("PREVIOUSPOINTBALANCESIGN");

            /** ポイント残高符号。 */
            public static final Key POINT_BALANCE_SIGN = pointKey("POINTBALANCESIGN");

            /** バリュー額。 */
            public static final Key VT_VALUE = pointKey("VT_VALUE");

            /** バリュータイプ。 */
            public static final Key VT_VALUE_TYPE = pointKey("VT_VALUETYPE");

            /** バリュー残高符号。 */
            public static final Key VT_BALANCE_TOTAL_SIGN = pointKey("VT_BALANCETOTALSIGN");

            /** バリュー残高。 */
            public static final Key VT_BALANCE_TOTAL = pointKey("VT_BALANCETOTAL");

            /** ハウスプリペイド取引番号。 */
            public static final Key VT_DEAL_NO = pointKey("VT_DEALNO");

            /** シーケンスNo。 */
            public static final Key VT_SEQ_NO = pointKey("VT_SEQNO");

            /** 基本バリュー残高符号。 */
            public static final Key VT_BALANCE_BASIC_SIGN = pointKey("VT_BALANCEBASICSIGN");

            /** 基本バリュー残高。 */
            public static final Key VT_BALANCE_BASIC = pointKey("VT_BALANCEBASIC");

            /** ボーナスバリュー残高符号。 */
            public static final Key VT_BALANCE_BONUS_SIGN = pointKey("VT_BALANCEBONUSSIGN");

            /** ボーナスバリュー残高。 */
            public static final Key VT_BALANCE_BONUS = pointKey("VT_BALANCEBONUS");

            /** 基本バリュー有効期限。 */
            public static final Key VT_EXPIRE_DATE_BASIC = pointKey("VT_EXPIREDATEBASIC");

            /** ボーナスバリュー有効期限。 */
            public static final Key VT_EXPIRE_DATE_BONUS = pointKey("VT_EXPIREDATEBONUS");

            /** 入金限度額。 */
            public static final Key VT_VALUE_DEPOSIT_MAX = pointKey("VT_VALUEDEPOSITMAX");

            /** クーポンバリュー残高符号。 */
            public static final Key VT_BALANCE_COUPON_SIGN = pointKey("VT_BALANCECOUPONSIGN");

            /** クーポンバリュー残高。 */
            public static final Key VT_BALANCE_COUPON = pointKey("VT_BALANCECOUPON");

            /** クーポンバリュー有効期限。 */
            public static final Key VT_EXPIRE_DATE_COUPON = pointKey("VT_EXPIREDATECOUPON");

            /** ポイント有効期限。 */
            public static final Key VT_EXPIRE_DATE_TIME_POINT = pointKey("VT_EXPIREDATETIMEPOINT");

            /** 付与ポイント額。 */
            public static final Key VT_POINT_GIVEN = pointKey("VT_POINTGIVEN");

            /** ポイント入金限度額。 */
            public static final Key VT_POINT_DEPOSIT_MAX = pointKey("VT_POINTDEPOSITMAX");

            /** 利用ポイント額。 */
            public static final Key VT_POINT_WITH_DRAW = pointKey("VT_POINTWITHDRAW");

            // サービス事業者独自項目（Ponta）
            /** 書込先会員ID。 */
            public static final Key REFLECTED_MEMBER_ID = pointKey("REFLECTEDMEMBERID");

            /** ポイント利用区分。 */
            public static final Key POINT_USE_TYPE = pointKey("POINTUSETYPE");

            /** ポイント利用符号。 */
            public static final Key POINT_USE_SIGN = pointKey("POINTUSESIGN");

            /** 利用可能ポイント区分1。 */
            public static final Key AVAILABLE_POINT_TYPE = pointKey("AVAILABLEPOINTTYPE");

            /** 会員状態区分。 */
            public static final Key MEMBER_STATUS = pointKey("MEMBERSTATUS");

            /** ポイント利用停止区分。 */
            public static final Key BAN_REASON = pointKey("BANREASON");

            /** 汎用グループ区分。 */
            public static final Key GROUP_TYPE = pointKey("GROUPTYPE");

            /** 汎用グループ名称。 */
            public static final Key GROUP_NAME = pointKey("GROUPNAME");

            /** 最終失効ポイント数符号。 */
            public static final Key LAST_LAPSE_POINT_SIGN = pointKey("LASTLAPSEPOINTSIGN");

            /** 最終失効ポイント数。 */
            public static final Key LAST_LAPSE_POINT = pointKey("LASTLAPSEPOINT");

            /** 最終失効日。 */
            public static final Key LAST_LAPSE_DATE = pointKey("LASTLAPSEDATE");

            /** ポイント最終変動日。 */
            public static final Key LAST_FLUCTUATION_DATE = pointKey("LASTFLUCTUATIONDATE");

            /** ポイント最終変動時刻。 */
            public static final Key LAST_FLUCTUATION_TIME = pointKey("LASTFLUCTUATIONTIME");

            /** 入会取引先コード。 */
            public static final Key ADMISSION_CLIENT = pointKey("ADMISSIONCLIENT");

            /** 提携社ランク(LMセット)。 */
            public static final Key RANK_AREA_LM = pointKey("RANKAREALM");

            /** 提携社ランク(各社セット)。 */
            public static final Key RANK_AREA_PARTNER = pointKey("RANKAREAPARTNER");

            /** 提携社利用回数。 */
            public static final Key USE_COUNT = pointKey("USECOUNT");

            /** 提携社来店回数。 */
            public static final Key VISIT_COUNT = pointKey("VISITCOUNT");

            /** 提携社取引金額。 */
            public static final Key DEAL_AMOUNT = pointKey("DEALAMOUNT");

            // サービス事業者独自項目（楽天）

            /** 会員識別タイプ。 */
            public static final Key MEMBER_ID_TYPE = pointKey("MEMBERIDTYPE");

            /** 取引コード。 */
            public static final Key ORDER_CODE = pointKey("ORDERCODE");

            /** 加盟店名長。 */
            public static final Key MEMBER_SHOP_NAME_SIZE = pointKey("MEMBERSHOPNAMESIZE");

            /** 加盟店名。 */
            public static final Key MEMBER_SHOP_NAME = pointKey("MEMBERSHOPNAME");

            /** 店舗名長。 */
            public static final Key SHOP_NAME_SIZE = pointKey("SHOPNAMESIZE");

            /** 店舗名。 */
            public static final Key SHOP_NAME = pointKey("SHOPNAME");

            /** 保有ポイント数。 */
            public static final Key RETAIN_POINTS = pointKey("RETAINPOINTS");

            /** 利用可能ポイント数。 */
            public static final Key AVAILABLE_POINTS = pointKey("AVAILABLEPOINTS");

            /** 楽天会員ランク。 */
            public static final Key RANK = pointKey("RANK");

            /** 楽天会員ランク名称。 */
            public static final Key RANK_NAME = pointKey("RANKNAME");

            /** 付与可能フラグ。 */
            public static final Key IS_INVESTABLE = pointKey("ISINVESTABLE");

            /** 充当可能フラグ。 */
            public static final Key IS_USEABLE = pointKey("ISUSEABLE");

            /** 付与取消可能フラグ。 */
            public static final Key IS_INVESTCANCELABLE = pointKey("ISINVESTCANCELABLE");

            /** 充当取消可能フラグ。 */
            public static final Key IS_USECANCELABLE = pointKey("ISUSECANCELABLE");

            /** メッセージ１文言長。 */
            public static final Key TEXT1_SIZE = pointKey("TEXT1SIZE");

            /** メッセージ１文言。 */
            public static final Key TEXT1 = pointKey("TEXT1");

            /** メッセージ１画像ID。 */
            public static final Key IMAGEID1 = pointKey("IMAGEID1");

            /** メッセージ２文言長。 */
            public static final Key TEXT2_SIZE = pointKey("TEXT2SIZE");

            /** メッセージ２文言。 */
            public static final Key TEXT2 = pointKey("TEXT2");

            /** メッセージ２画像ID。 */
            public static final Key IMAGEID2 = pointKey("IMAGEID2");

            /** 付与タイミングメッセージ長。 */
            public static final Key INVEST_TIMING_TEXT_SIZE = pointKey("INVESTTIMINGTEXTSIZE");

            /** 付与タイミングメッセージ。 */
            public static final Key INVEST_TIMING_TEXT = pointKey("INVESTTIMINGTEXT");

            // 下記 ポイント用レスポンス  phase1対象外
            //  ここから

            /** ポイント倍率。 */
            public static final Key POINT_MAGNIFICATION = pointKey("POINTMAGNIFICATION");

            /** ボーナスポイント数。 */
            public static final Key BONUS_POINT = pointKey("BONUSPOINT");

            /** 今回ポイント合計。 */
            public static final Key POINT_TOTAL = pointKey("POINTTOTAL");

            /** 会員区分。*/
            public static final Key MEMBER_TYPE = pointKey("MEMBERTYPE");

            /** 引換券発行単位。 */
            public static final Key COUPON_ISSUE_UNIT = pointKey("COUPONISSUEUNIT");

            /** 引換券発行枚数。 */
            public static final Key COUPON_ISSUE_NUMBER = pointKey("COUPONISSUENUMBER");

            /** 会員氏名（漢字）。 */
            public static final Key MEMBER_NAME_KANJI = pointKey("MEMBERNAMEKANJI");

            /** 会員氏名（カナ） 。 */
            public static final Key MEMBER_NAME_KANA = pointKey("MEMBERNAMEKANA");

            /** 印字メッセージ1。 */
            public static final Key PRINT_MESSAGE_1 = pointKey("PRINTMESSAGE1");

            /** 印字メッセージ2。 */
            public static final Key PRINT_MESSAGE_2 = pointKey("PRINTMESSAGE2");

            /** 印字メッセージ3。 */
            public static final Key PRINT_MESSAGE_3 = pointKey("PRINTMESSAGE3");

            /** 印字メッセージ4。 */
            public static final Key PRINT_MESSAGE_4 = pointKey("PRINTMESSAGE4");

            /** ポイントセンタ使用域1。 */
            public static final Key POINT_CENTER_USE_AREA_1 = pointKey("POINTCENTERUSEAREA1");

            /** ポイントセンタ使用域2。 */
            public static final Key POINT_CENTER_USE_AREA_2 = pointKey("POINTCENTERUSEAREA2");

            /** 予備欄。 */
            public static final Key OTHER_2 = pointKey("OTHER2");

            /** ポイント有効期限。 */
            public static final Key POINT_EXPIRY = pointKey("POINTEXPIRY");

            /** 予備欄。 */
            public static final Key OTHER_1 = pointKey("OTHER1");

             //ここまで

            /**
             * <p>
             * privateコンストラクタ。
             * </p>
             *
             * @author d317450
             *
             * @param text キー名
             */
            private Point(final String text) {
                super(text);
            }

            /**
             * <p>
             * 決済共通レスポンスからすべてのレスポンスをMapで取得する。
             * </p>
             *
             * @author d317450
             *
             * @param paymentResponse 決済共通レスポンス
             * @return レスポンスマップ
             */
            public static Map<PaymentResponse.Key, String> entry(PaymentResponse paymentResponse) {
                return entry(POINT_KEY_MAP, paymentResponse);
            }

            /**
             * <p>
             * Keyを生成する。
             * </p>
             *
             * @author d317450
             *
             * @param text キー名
             * @return Keyインスタンス
             */
            private static Point pointKey(String text) {
                // Key生成
                Point key = new Point(text);
                // Mapに追加する
                POINT_KEY_MAP.put(key.name(), key);

                return key;
            }
        }

        /**
         * <p>
         * 取引外決済共通レスポンスパラメータ名定義。
         * </p>
         *
         * @author cc19360
         */
        public static class DealOut extends Common {
            /** キー名→列挙値マップ。 */
            private static final Map<String, PaymentResponse.Key> DEAL_OUT_KEY_MAP = new HashMap<>(COMMON_KEY_MAP);

            // 共通
            /** 結果コード。 */
            public static final Key IDENTIFICATIONCODE = dealOutKey("IDENTIFICATIONCODE");

            /** センタ処理時刻. */
            public static final Key CENTER_PROC_TIME = dealOutKey("CENTERPROCTIME");

            /** 被仕向会社名称. */
            public static final Key INDCCOMPNAME = dealOutKey("INDCCOMPNAME");

            // 日計
            /** 日計報告日時. */
            public static final Key DAILY_ACCOUNT_REPORT_DATE = dealOutKey("DAILYACCOUNTREPORTDATE");

            /** 日計開始日時(FROM). */
            public static final Key DAILY_ACCOUNT_START_DATE = dealOutKey("DAILYACCOUNTSTARTDATE");

            /** 日計終了日時(TO). */
            public static final Key DAILY_ACCOUNT_FINAL_DATE = dealOutKey("DAILYACCOUNTFINALDATE");

            /** クレジットカード売上合計件数. */
            public static final Key CREDIT_CARD_SALES_TOTAL_COUNT = dealOutKey("CREDITCARDSALESTOTALCOUNT");

            /** クレジットカード売上取消合計件数. */
            public static final Key CREDIT_CARD_SALES_CANCEL_TOTAL_COUNT =
                dealOutKey("CREDITCARDSALESCANCELTOTALCOUNT");

            /** クレジットカード返品合計件数. */
            public static final Key CREDIT_CARD_RETURN_TOTAL_COUNT = dealOutKey("CREDITCARDRETURNTOTALCOUNT");

            /** クレジットカードオーソリ予約合計件数. */
            public static final Key CREDIT_CARD_AUTH_RESERVATION_TOTAL_COUNT =
                dealOutKey("CREDITCARDAUTHRESERVATIONTOTALCOUNT");

            /** クレジットカードオーソリ予約取消合計件数. */
            public static final Key CREDIT_CARD_AUTH_RESERVATION_CANCEL_TOTAL_COUNT =
                dealOutKey("CREDITCARDAUTHRESERVATIONCANCELTOTALCOUNT");

            /** クレジットカード承認後売上合計件数. */
            public static final Key CREDIT_CARD_APPROVAL_SALES_TOTAL_COUNT =
                dealOutKey("CREDITCARDAPPROVALSALESTOTALCOUNT");

            /** クレジットカード承認後売上取消合計件数. */
            public static final Key CREDIT_CARD_APPROVAL_SALES_CANCEL_TOTAL_COUNT =
                dealOutKey("CREDITCARDAPPROVALSALESCANCELTOTALCOUNT");

            /** クレジットカード売上合計金額. */
            public static final Key CREDIT_CARD_SALES_TOTAL_AMOUNT = dealOutKey("CREDITCARDSALESTOTALAMOUNT");

            /** クレジットカード売上取消合計金額. */
            public static final Key CREDIT_CARD_SALES_CANCEL_TOTAL_AMOUNT =
                dealOutKey("CREDITCARDSALESCANCELTOTALAMOUNT");

            /** クレジットカード返品合計金額. */
            public static final Key CREDIT_CARD_RETURN_TOTAL_AMOUNT = dealOutKey("CREDITCARDRETURNTOTALAMOUNT");

            /** クレジットカードオーソリ予約合計金額. */
            public static final Key CREDIT_CARD_AUTH_RESERVATION_TOTAL_AMOUNT =
                dealOutKey("CREDITCARDAUTHRESERVATIONTOTALAMOUNT");

            /** クレジットカードオーソリ予約取消合計金額. */
            public static final Key CREDIT_CARD_AUTH_RESERVATION_CANCEL_TOTAL_AMOUNT =
                dealOutKey("CREDITCARDAUTHRESERVATIONCANCELTOTALAMOUNT");

            /** クレジットカード承認後売上合計金額. */
            public static final Key CREDIT_CARD_APPROVAL_SALES_TOTAL_AMOUNT =
                dealOutKey("CREDITCARDAPPROVALSALESTOTALAMOUNT");

            /** クレジットカード承認後売上取消合計金額. */
            public static final Key CREDIT_CARD_APPROVAL_SALES_CANCEL_TOTAL_AMOUNT =
                dealOutKey("CREDITCARDAPPROVALSALESCANCELTOTALAMOUNT");

            /** 銀聯売上 合計件数. */
            public static final Key GINREN_SALES_TOTAL_COUNT = dealOutKey("GINRENSALESTOTALCOUNT");

            /** 銀聯取消 合計件数. */
            public static final Key GINREN_SALES_CANCEL_TOTAL_COUNT = dealOutKey("GINRENSALESCANCELTOTALCOUNT");

            /** 銀聯売上 合計金額. */
            public static final Key GINREN_SALES_TOTAL_AMOUNT = dealOutKey("GINRENSALESTOTALAMOUNT");

            /** 銀聯取消 合計金額. */
            public static final Key GINREN_SALES_CANCEL_TOTAL_AMOUNT = dealOutKey("GINRENSALESCANCELTOTALAMOUNT");

            /** ポイント付与合計件数. */
            public static final Key HOUSE_POINT_GRANT_TOTAL_COUNT = dealOutKey("HOUSEPOINTGRANTTOTALCOUNT");

            /** ポイント付与取消合計件数. */
            public static final Key HOUSE_POINT_GRANT_CANCEL_TOTAL_COUNT =
                dealOutKey("HOUSEPOINTGRANTCANCELTOTALCOUNT");

            /** ポイント加算合計件数. */
            public static final Key HOUSE_POINT_ADDITION_TOTAL_COUNT = dealOutKey("HOUSEPOINTADDITIONTOTALCOUNT");

            /** ポイント加算取消合計件数. */
            public static final Key HOUSE_POINT_ADDITION_CANCEL_TOTAL_COUNT =
                dealOutKey("HOUSEPOINTADDITIONCANCELTOTALCOUNT");

            /** ポイント利用合計件数. */
            public static final Key HOUSE_POINT_USE_TOTAL_COUNT = dealOutKey("HOUSEPOINTUSETOTALCOUNT");

            /** ポイント利用取消合計件数. */
            public static final Key HOUSE_POINT_USE_CANCEL_TOTAL_COUNT = dealOutKey("HOUSEPOINTUSECANCELTOTALCOUNT");

            /** 返金(金額)合計件数. */
            public static final Key HOUSE_POINT_REFUND_AMOUNT_TOTAL_COUNT =
                dealOutKey("HOUSEPOINTREFUNDAMOUNTTOTALCOUNT");

            /** 返金(ポイント)合計件数. */
            public static final Key HOUSE_POINT_REFUND_POINT_TOTAL_COUNT =
                dealOutKey("HOUSEPOINTREFUNDPOINTTOTALCOUNT");

            /** 来店ポイント合計件数. */
            public static final Key HOUSE_POINT_VISIT_POINT_TOTAL_COUNT = dealOutKey("HOUSEPOINTVISITPOINTTOTALCOUNT");

            /** 来店ポイント取消合計件数. */
            public static final Key HOUSE_POINT_VISIT_POINT_CANCEL_TOTAL_COUNT =
                dealOutKey("HOUSEPOINTVISITPOINTCANCELTOTALCOUNT");

            /** ポイント付与合計金額. */
            public static final Key HOUSE_POINT_GRANT_TOTAL_AMOUNT = dealOutKey("HOUSEPOINTGRANTTOTALAMOUNT");

            /** ポイント付与取消合計金額. */
            public static final Key HOUSE_POINT_GRANT_CANCEL_TOTAL_AMOUNT =
                dealOutKey("HOUSEPOINTGRANTCANCELTOTALAMOUNT");

            /** ポイント加算合計金額. */
            public static final Key HOUSE_POINT_ADDITION_TOTAL_AMOUNT = dealOutKey("HOUSEPOINTADDITIONTOTALAMOUNT");

            /** ポイント加算取消合計金額. */
            public static final Key HOUSE_POINT_ADDITION_CANCEL_TOTAL_AMOUNT =
                dealOutKey("HOUSEPOINTADDITIONCANCELTOTALAMOUNT");

            /** ポイント利用合計金額. */
            public static final Key HOUSE_POINT_USE_TOTAL_AMOUNT = dealOutKey("HOUSEPOINTUSETOTALAMOUNT");

            /** ポイント利用取消合計金額. */
            public static final Key HOUSE_POINT_USE_CANCEL_TOTAL_AMOUNT = dealOutKey("HOUSEPOINTUSECANCELTOTALAMOUNT");

            /** 返金(金額)合計金額. */
            public static final Key HOUSE_POINT_REFUND_AMOUNT_TOTAL_AMOUNT =
                dealOutKey("HOUSEPOINTREFUNDAMOUNTTOTALAMOUNT");

            /** 返金(ポイント)合計金額. */
            public static final Key HOUSE_POINT_REFUND_POINT_TOTAL_AMOUNT =
                dealOutKey("HOUSEPOINTREFUNDPOINTTOTALAMOUNT");

            /** 来店ポイント合計金額. */
            public static final Key HOUSE_POINT_VISIT_POINT_TOTAL_AMOUNT =
                dealOutKey("HOUSEPOINTVISITPOINTTOTALAMOUNT");

            /** 来店ポイント取消合計金額. */
            public static final Key HOUSE_POINT_VISIT_POINT_CANCEL_TOTAL_AMOUNT =
                dealOutKey("HOUSEPOINTVISITPOINTCANCELTOTALAMOUNT");

            /** 入金合計件数. */
            public static final Key HOUSE_PREPAID_PAYMENT_TOTAL_COUNT = dealOutKey("HOUSEPREPAIDPAYMENTTOTALCOUNT");

            /** 入金取消合計件数. */
            public static final Key HOUSE_PREPAID_PAYMENT_CANCEL_TOTAL_COUNT =
                dealOutKey("HOUSEPREPAIDPAYMENTCANCELTOTALCOUNT");

            /** 利用合計件数. */
            public static final Key HOUSE_PREPAID_USE_TOTAL_COUNT = dealOutKey("HOUSEPREPAIDUSETOTALCOUNT");

            /** 利用取消合計件数. */
            public static final Key HOUSE_PREPAID_USE_CANCEL_TOTAL_COUNT =
                dealOutKey("HOUSEPREPAIDUSECANCELTOTALCOUNT");

            /** 返品合計件数. */
            public static final Key HOUSE_PREPAID_RETURN_TOTAL_COUNT = dealOutKey("HOUSEPREPAIDRETURNTOTALCOUNT");

            /** 一部返品合計件数. */
            public static final Key HOUSE_PREPAID_SOME_RETURN_TOTAL_COUNT =
                dealOutKey("HOUSEPREPAIDSOMERETURNTOTALCOUNT");

            /** 返品取消合計件数. */
            public static final Key HOUSE_PREPAID_RETURN_CANCEL_TOTAL_COUNT =
                dealOutKey("HOUSEPREPAIDRETURNCANCELTOTALCOUNT");

            /** クーポン付与合計件数. */
            public static final Key HOUSE_PREPAID_COUPON_GRANT_TOTAL_COUNT =
                dealOutKey("HOUSEPREPAIDCOUPONGRANTTOTALCOUNT");

            /** クーポン付与取消合計件数. */
            public static final Key HOUSE_PREPAID_COUPON_GRANT_CANCEL_TOTAL_COUNT =
                dealOutKey("HOUSEPREPAIDCOUPONGRANTCANCELTOTALCOUNT");

            /** 現金クーポン付与合計件数. */
            public static final Key HOUSE_PREPAID_CASH_COUPON_GRANT_TOTAL_COUNT =
                dealOutKey("HOUSEPREPAIDCASHCOUPONGRANTTOTALCOUNT");

            /** 現金クーポン付与取消合計件数. */
            public static final Key HOUSE_PREPAID_CASH_COUPON_GRANT_CANCEL_TOTAL_COUNT =
                dealOutKey("HOUSEPREPAIDCASHCOUPONGRANTCANCELTOTALCOUNT");

            /** ポイント付与合計件数. */
            public static final Key HOUSE_PREPAID_POINT_GRANT_TOTAL_COUNT =
                dealOutKey("HOUSEPREPAIDPOINTGRANTTOTALCOUNT");

            /** ポイント現金付与合計件数. */
            public static final Key HOUSE_PREPAID_POINT_CASH_TOTAL_COUNT =
                dealOutKey("HOUSEPREPAIDPOINTCASHTOTALCOUNT");

            /** ポイント付与取消合計件数. */
            public static final Key HOUSE_PREPAID_POINT_GRANT_CANCEL_TOTAL_COUNT =
                dealOutKey("HOUSEPREPAIDPOINTGRANTCANCELTOTALCOUNT");

            /** ポイント利用合計件数. */
            public static final Key HOUSE_PREPAID_POINT_USE_TOTAL_COUNT = dealOutKey("HOUSEPREPAIDPOINTUSETOTALCOUNT");

            /** ポイント利用取消合計件数. */
            public static final Key HOUSE_PREPAID_POINT_USE_CANCEL_TOTAL_COUNT =
                dealOutKey("HOUSEPREPAIDPOINTUSECANCELTOTALCOUNT");

            /** 入金合計金額. */
            public static final Key HOUSE_PREPAID_PAYMENT_TOTAL_AMOUNT = dealOutKey("HOUSEPREPAIDPAYMENTTOTALAMOUNT");

            /** 入金取消合計金額. */
            public static final Key HOUSE_PREPAID_PAYMENT_CANCEL_TOTAL_AMOUNT =
                dealOutKey("HOUSEPREPAIDPAYMENTCANCELTOTALAMOUNT");

            /** 利用合計金額. */
            public static final Key HOUSE_PREPAID_USE_TOTAL_AMOUNT = dealOutKey("HOUSEPREPAIDUSETOTALAMOUNT");

            /** 利用取消合計金額. */
            public static final Key HOUSE_PREPAID_USE_CANCEL_TOTAL_AMOUNT =
                dealOutKey("HOUSEPREPAIDUSECANCELTOTALAMOUNT");

            /** 返品合計金額. */
            public static final Key HOUSE_PREPAID_RETURN_TOTAL_AMOUNT = dealOutKey("HOUSEPREPAIDRETURNTOTALAMOUNT");

            /** 一返品合計金額. */
            public static final Key HOUSE_PREPAID_SOME_RETURN_TOTAL_AMOUNT =
                dealOutKey("HOUSEPREPAIDSOMERETURNTOTALAMOUNT");

            /** 返品取消合計金額. */
            public static final Key HOUSE_PREPAID_RETURN_CANCEL_TOTAL_AMOUNT =
                dealOutKey("HOUSEPREPAIDRETURNCANCELTOTALAMOUNT");

            /** クーポン付与合計金額. */
            public static final Key HOUSE_PREPAID_COUPON_GRANT_TOTAL_AMOUNT =
                dealOutKey("HOUSEPREPAIDCOUPONGRANTTOTALAMOUNT");

            /** クーポン付与取消合計金額. */
            public static final Key HOUSE_PREPAID_COUPON_GRANT_CANCEL_TOTAL_AMOUNT =
                dealOutKey("HOUSEPREPAIDCOUPONGRANTCANCELTOTALAMOUNT");

            /** 現金クーポン付与合計金額. */
            public static final Key HOUSE_PREPAID_CASH_COUPON_GRANT_TOTAL_AMOUNT =
                dealOutKey("HOUSEPREPAIDCASHCOUPONGRANTTOTALAMOUNT");

            /** 現金クーポン付与取消合計金額. */
            public static final Key HOUSE_PREPAID_CASH_COUPON_GRANT_CANCEL_TOTAL_AMOUNT =
                dealOutKey("HOUSEPREPAIDCASHCOUPONGRANTCANCELTOTALAMOUNT");

            /** ポイント付与合計金額. */
            public static final Key HOUSE_PREPAID_POINT_GRANT_TOTAL_AMOUNT =
                dealOutKey("HOUSEPREPAIDPOINTGRANTTOTALAMOUNT");

            /** ポイント現金付与合計金額. */
            public static final Key HOUSEPREPAID_POINT_CASH_TOTAL_AMOUNT =
                dealOutKey("HOUSEPREPAIDPOINTCASHTOTALAMOUNT");

            /** ポイント付与取消合計金額. */
            public static final Key HOUSE_PREPAID_POINT_GRANT_CANCEL_TOTAL_AMOUNT =
                dealOutKey("HOUSEPREPAIDPOINTGRANTCANCELTOTALAMOUNT");

            /** ポイント利用合計金額. */
            public static final Key HOUSE_PREPAID_POINT_USE_TOTAL_AMOUNT =
                dealOutKey("HOUSEPREPAIDPOINTUSETOTALAMOUNT");

            /** ポイント利用取消合計金額. */
            public static final Key HOUSE_PREPAID_POINT_USE_CANCEL_TOTAL_AMOUNT =
                dealOutKey("HOUSEPREPAIDPOINTUSECANCELTOTALAMOUNT");

            /** 付与合計件数. */
            public static final Key PONTA_GRANT_TOTAL_COUNT = dealOutKey("PONTAGRANTTOTALCOUNT");

            /** 利用合計件数. */
            public static final Key PONTA_USE_TOTAL_COUNT = dealOutKey("PONTAUSETOTALCOUNT");

            /** 付与+利用合計件数. */
            public static final Key PONTA_GRANT_USE_TOTAL_COUNT = dealOutKey("PONTAGRANTUSETOTALCOUNT");

            /** 付与取消合計件数. */
            public static final Key PONTA_GRANT_CANCEL_TOTAL_COUNT = dealOutKey("PONTAGRANTCANCELTOTALCOUNT");

            /** 利用取消合計件数. */
            public static final Key PONTA_USE_CANCEL_TOTAL_COUNT = dealOutKey("PONTAUSECANCELTOTALCOUNT");

            /** 付与+利用取消合計件数. */
            public static final Key PONTA_GRANT_USE_CANCEL_TOTAL_COUNT = dealOutKey("PONTAGRANTUSECANCELTOTALCOUNT");

            /** 付与合計金額. */
            public static final Key PONTA_GRANT_TOTAL_AMOUNT = dealOutKey("PONTAGRANTTOTALAMOUNT");

            /** 利用合計金額. */
            public static final Key PONTA_USE_TOTAL_AMOUNT = dealOutKey("PONTAUSETOTALAMOUNT");

            /** 付与+利用　付与合計金額. */
            public static final Key PONTA_GRANT_USE_GRANT_TOTAL_AMOUNT = dealOutKey("PONTAGRANTUSEGRANTTOTALAMOUNT");

            /** 付与+利用　利用合計金額. */
            public static final Key PONTA_GRANT_USE_USE_TOTAL_AMOUNT = dealOutKey("PONTAGRANTUSEUSETOTALAMOUNT");

            /** 付与取消合計金額. */
            public static final Key PONTA_GRANT_CANCEL_TOTAL_AMOUNT = dealOutKey("PONTAGRANTCANCELTOTALAMOUNT");

            /** 利用取消合計金額. */
            public static final Key PONTA_USE_CANCEL_TOTAL_AMOUNT = dealOutKey("PONTAUSECANCELTOTALAMOUNT");

            /** 付与+利用取消　付与合計金額. */
            public static final Key PONTA_GRANT_USE_CANCEL_GRANT_TOTAL_AMOUNT =
                dealOutKey("PONTAGRANTUSECANCELGRANTTOTALAMOUNT");

            /** 付与+利用取消　利用合計金額. */
            public static final Key PONTA_GRANT_USE_CANCEL_USE_TOTAL_AMOUNT =
                dealOutKey("PONTAGRANTUSECANCELUSETOTALAMOUNT");

            /** 予備欄. */
            public static final Key OTHER1 = dealOutKey("OTHER1");

            // 疎通確認
            /** 端末利用開始日. */
            public static final Key USE_START_DAY = dealOutKey("USESTARTDAY");

            /** 端末利用停止日. */
            public static final Key USE_END_DAY = dealOutKey("USEENDDAY");

            /** クレジット利用フラグ. */
            public static final Key CREDIT_USE_FLG = dealOutKey("CREDITUSEFLG");

            /** 銀聯利用フラグ. */
            public static final Key GINREN_USE_FLG = dealOutKey("GINRENUSEFLG");

            /** ハウスポイント利用フラグ. */
            public static final Key HOUSE_POINT_USE_FLG = dealOutKey("HOUSEPOINTUSEFLG");

            /** ハウスプリペイド利用フラグ. */
            public static final Key HOUSE_PREPAID_USE_FLG = dealOutKey("HOUSEPREPAIDUSEFLG");

            /** Ponta利用フラグ. */
            public static final Key PONTA_USE_FLG = dealOutKey("PONTAUSEFLG");

            /** クーポン利用フラグ. */
            public static final Key COUPON_USE_FLG = dealOutKey("COUPONUSEFLG");

            /** 端末形態. */
            public static final Key TERMINAL_MOBILE = dealOutKey("TERMINALMOBILE");

            /** 決済連動利用フラグ. */
            public static final Key PAYMENT_LINK_USE_FLG = dealOutKey("PAYMENTLINKUSEFLG");

            /** クレジット-決済GW IPアドレス. */
            public static final Key CREDIT_IP_ADDRESS = dealOutKey("CREDITIPADDRESS");

            /** クレジット-決済GW ポートNo.. */
            public static final Key CREDIT_PORT_NO = dealOutKey("CREDITPORTNO");

            /** クレジット-利用開始日. */
            public static final Key CREDIT_USE_START_DAY = dealOutKey("CREDITUSESTARTDAY");

            /** クレジット-利用停止日. */
            public static final Key CREDIT_USE_END_DAY = dealOutKey("CREDITUSEENDDAY");

            /** クレジット-加盟店業種コード. */
            public static final Key CREDIT_MBR_STORE_TYPE_CODE = dealOutKey("CREDITMBRSTORETYPECODE");

            /** クレジット-加盟店会社コード. */
            public static final Key CREDIT_MBR_STORE_COMP_CODE = dealOutKey("CREDITMBRSTORECOMPCODE");

            /** クレジット-加盟店端末番号. */
            public static final Key CREDIT_MBR_STORE_TERM_NO = dealOutKey("CREDITMBRSTORETERMNO");

            /** クレジット-加盟店番号. */
            public static final Key CREDIT_MBR_STORE_NO = dealOutKey("CREDITMBRSTORENO");

            /** クレジット-加盟店名称（カナ）. */
            public static final Key CREDIT_MEMBER_STORE_NAME_KANA = dealOutKey("CREDITMEMBERSTORENAMEKANA");

            /** クレジット-商品コード. */
            public static final Key CREDIT_CMDT_CODE = dealOutKey("CREDITCMDTCODE");

            /** クレジット-加盟店名（大文字英字）. */
            public static final Key CREDIT_MEMBER_STORE_NAME_ENGLISH = dealOutKey("CREDITMEMBERSTORENAMEENGLISH");

            /** クレジット-所在地（大文字英字）. */
            public static final Key CREDIT_ADDRESS_ENGLISH = dealOutKey("CREDITADDRESSENGLISH");

            /** クレジット-加盟店名称. */
            public static final Key CREDIT_MEMBER_STORE_NAME = dealOutKey("CREDITMEMBERSTORENAME");

            /** クレジット-加盟店電話番号. */
            public static final Key CREDIT_PHONE_NO = dealOutKey("CREDITPHONENO");

            /** クレジット-業務サブコード. */
            public static final Key CREDIT_BIZ_SUB_CD = dealOutKey("CREDITBIZSUBCD");

            /** クレジット-セキュリティコード入力画面. */
            public static final Key CREDIT_SECURITY_CD_INPUT = dealOutKey("CREDITSECURITYCDINPUT");

            /** クレジット-商品コード入力画面. */
            public static final Key CREDIT_ITEM_CD_INPUT = dealOutKey("CREDITITEMCDINPUT");

            /** クレジット-税その他入力画面. */
            public static final Key CREDIT_TAX_OTHER_INPUT = dealOutKey("CREDITTAXOTHERINPUT");

            /** クレジット-KID入力画面. */
            public static final Key CREDIT_KID_INPUT = dealOutKey("CREDITKIDINPUT");

            /** クレジット-支払区分「一括」. */
            public static final Key CREDIT_PAYMENT_LUMP = dealOutKey("CREDITPAYMENTLUMP");

            /** クレジット-支払区分「ﾎﾞｰﾅｽ一括」. */
            public static final Key CREDIT_PAYMENT_BONUS_LUMP = dealOutKey("CREDITPAYMENTBONUSLUMP");

            /** クレジット-支払区分「ﾎﾞｰﾅｽ回数指定」. */
            public static final Key CREDIT_PAYMENT_BONUS = dealOutKey("CREDITPAYMENTBONUS");

            /** クレジット-支払区分「ﾎﾞｰﾅｽ月指定」. */
            public static final Key CREDIT_PAYMENT_BONUS_MONTH = dealOutKey("CREDITPAYMENTBONUSMONTH");

            /** クレジット-支払区分「ﾎﾞｰﾅｽ複数月」. */
            public static final Key CREDIT_PAYMENT_BONUS_MONTHS = dealOutKey("CREDITPAYMENTBONUSMONTHS");

            /** クレジット-支払区分「ﾎﾞｰﾅｽ複数月・金額指定」. */
            public static final Key CREDIT_PAYMENT_BONUS_MONTHS_AMT = dealOutKey("CREDITPAYMENTBONUSMONTHSAMT");

            /** クレジット-支払区分「ﾎﾞｰﾅｽ併用（開始月、金額指定）」. */
            public static final Key CREDIT_PAY_BONUS_COMB_AMT = dealOutKey("CREDITPAYBONUSCOMBAMT");

            /** クレジット-支払区分「ﾎﾞｰﾅｽ併用（開始月、回数、ﾎﾞｰﾅｽ金額指定）」. */
            public static final Key CREDIT_PAY_BONUS_COMB_BONUS_AMT = dealOutKey("CREDITPAYBONUSCOMBBONUSAMT");

            /** クレジット-支払区分「ﾎﾞｰﾅｽ併用（開始月、回数、複数月指定）」. */
            public static final Key CREDIT_PAY_BONUS_COMB_MONTHS = dealOutKey("CREDITPAYBONUSCOMBMONTHS");

            /** クレジット-支払区分「ﾎﾞｰﾅｽ併用（開始月、回数、複数月、金額指定）」. */
            public static final Key CREDIT_PAY_BONUS_COMB_MONTHS_AMT = dealOutKey("CREDITPAYBONUSCOMBMONTHSAMT");

            /** クレジット-支払区分「分割（開始月、回数指定）」. */
            public static final Key CREDIT_PAYMENT_INST = dealOutKey("CREDITPAYMENTINST");

            /** クレジット-支払区分「分割（開始月、回数、金額指定）」. */
            public static final Key CREDIT_PAYMENT_INST_AMT = dealOutKey("CREDITPAYMENTINSTAMT");

            /** クレジット-支払区分「分割（開始月、回数、初回金額指定）」. */
            public static final Key CREDIT_PAYMENT_INST_FIRST_AMT = dealOutKey("CREDITPAYMENTINSTFIRSTAMT");

            /** クレジット-支払区分「分割2回（開始月、回数指定）」. */
            public static final Key CREDIT_PAYMENT_INST_TWICE = dealOutKey("CREDITPAYMENTINSTTWICE");

            /** クレジット-支払区分「リボ」. */
            public static final Key CREDIT_PAYMENT_REVO = dealOutKey("CREDITPAYMENTREVO");

            /** クレジット-クレジットカード（MS）. */
            public static final Key CREDIT_CARD_MS = dealOutKey("CREDITCARDMS");

            /** クレジット-クレジットカード（IC）. */
            public static final Key CREDIT_CARD_IC = dealOutKey("CREDITCARDIC");

            /** クレジット-PINバイパス. */
            public static final Key CREDIT_PIN_BYPASS = dealOutKey("CREDITPINBYPASS");

            /** 銀聯-決済GW IPアドレス. */
            public static final Key GINREN_IP_ADDRESS = dealOutKey("GINRENIPADDRESS");

            /** 銀聯-決済GW ポートNo.. */
            public static final Key GINREN_PORT_NO = dealOutKey("GINRENPORTNO");

            /** 銀聯-利用開始日. */
            public static final Key GINREN_USE_START_DAY = dealOutKey("GINRENUSESTARTDAY");

            /** 銀聯-利用停止日. */
            public static final Key GINREN_USE_END_DAY = dealOutKey("GINRENUSEENDDAY");

            /** ハウスポイント-決済GW IPアドレス. */
            public static final Key HOUSE_POINT_IP_ADDRESS = dealOutKey("HOUSEPOINTIPADDRESS");

            /** ハウスポイント-決済GW ポートNo.. */
            public static final Key HOUSE_POINT_PORT_NO = dealOutKey("HOUSEPOINTPORTNO");

            /** ハウスポイント-利用開始日. */
            public static final Key HOUSE_POINT_USE_START_DAY = dealOutKey("HOUSEPOINTUSESTARTDAY");

            /** ハウスポイント-利用停止日. */
            public static final Key HOUSE_POINT_USE_END_DAY = dealOutKey("HOUSEPOINTUSEENDDAY");

            /** ハウスポイント-ポイント付与業務フラグ. */
            public static final Key HOUSE_POINT_POINT_BIZ_FLG = dealOutKey("HOUSEPOINTPOINTBIZFLG");

            /** ハウスポイント-ポイント付与取消業務フラグ. */
            public static final Key HOUSE_POINT_POINT_REV_BIZ_FLG = dealOutKey("HOUSEPOINTPOINTREVBIZFLG");

            /** ハウスポイント-ポイント加算業務フラグ. */
            public static final Key HOUSE_POINT_POINT_ADD_BIZ_FLG = dealOutKey("HOUSEPOINTPOINTADDBIZFLG");

            /** ハウスポイント-ポイント加算取消業務フラグ. */
            public static final Key HOUSE_POINT_POINT_ADD_REV_BIZ_FLG = dealOutKey("HOUSEPOINTPOINTADDREVBIZFLG");

            /** ハウスポイント-ポイント減算業務フラグ. */
            public static final Key HOUSE_POINT_POINT_REDUCE_BIZ_FLG = dealOutKey("HOUSEPOINTPOINTREDUCEBIZFLG");

            /** ハウスポイント-ポイント減算取消業務フラグ. */
            public static final Key HOUSE_POINT_POINT_RE_REV_BIZ_FLG = dealOutKey("HOUSEPOINTPOINTREREVBIZFLG");

            /** ハウスポイント-ポイント利用業務フラグ. */
            public static final Key HOUSE_POINT_POINT_USE_BIZ_FLG = dealOutKey("HOUSEPOINTPOINTUSEBIZFLG");

            /** ハウスポイント-ポイント利用取消業務フラグ. */
            public static final Key HOUSE_POINT_POINT_USE_REV_BIZ_FLG = dealOutKey("HOUSEPOINTPOINTUSEREVBIZFLG");

            /** ハウスポイント-照会業務フラグ. */
            public static final Key HOUSE_POINT_INQUIRE_BIZ_FLG = dealOutKey("HOUSEPOINTINQUIREBIZFLG");

            /** ハウスポイント-返品（金額）業務フラグ. */
            public static final Key HOUSE_POINT_RET_POINT_BIZ_FLG = dealOutKey("HOUSEPOINTRETPOINTBIZFLG");

            /** ハウスポイント-返品（金額）取消業務フラグ. */
            public static final Key HOUSE_POINT_RET_POINT_REV_BIZ_FLG = dealOutKey("HOUSEPOINTRETPOINTREVBIZFLG");

            /** ハウスポイント-返品（ポイント）業務フラグ. */
            public static final Key HOUSE_POINT_RET_AMOUNT_BIZ_FLG = dealOutKey("HOUSEPOINTRETAMOUNTBIZFLG");

            /** ハウスポイント-返品（ポイント）取消業務フラグ. */
            public static final Key HOUSE_POINT_RET_AMOUNT_REV_BIZ_FLG = dealOutKey("HOUSEPOINTRETAMOUNTREVBIZFLG");

            /** ハウスポイント-来店ポイント業務フラグ. */
            public static final Key HOUSE_POINT_VISIT_POINT_BIZ_FLG = dealOutKey("HOUSEPOINTVISITPOINTBIZFLG");

            /** ハウスポイント-来店ポイント取消業務フラグ. */
            public static final Key HOUSE_POINT_VISIT_POINT_REV_BIZ_FLG = dealOutKey("HOUSEPOINTVISITPOINTREVBIZFLG");

            /** ハウスポイント-会員状態参照業務フラグ. */
            public static final Key HOUSE_POINT_MEM_STATUS_INQ_BIZ_FLG = dealOutKey("HOUSEPOINTMEMSTATUSINQBIZFLG");

            /** ハウスポイント-会員情報照会業務フラグ. */
            public static final Key HOUSE_POINT_MEM_INFO_INQ_BIZ_FLG = dealOutKey("HOUSEPOINTMEMINFOINQBIZFLG");

            /** ハウスプリペイド-決済GW IPアドレス. */
            public static final Key HOUSE_PREPAID_IP_ADDRESS = dealOutKey("HOUSEPREPAIDIPADDRESS");

            /** ハウスプリペイド-決済GW ポートNo.. */
            public static final Key HOUSE_PREPAID_PORT_NO = dealOutKey("HOUSEPREPAIDPORTNO");

            /** ハウスプリペイド-利用開始日. */
            public static final Key HOUSE_PREPAID_USE_START_DAY = dealOutKey("HOUSEPREPAIDUSESTARTDAY");

            /** ハウスプリペイド-利用停止日. */
            public static final Key HOUSE_PREPAID_USE_END_DAY = dealOutKey("HOUSEPREPAIDUSEENDDAY");

            /** ハウスプリペイド-POS番号入力有無フラグ. */
            public static final Key HOUSE_PREPAID_POS_NO_INPUT_FLG = dealOutKey("HOUSEPREPAIDPOSNOINPUTFLG");

            /** ハウスプリペイド-残高照会業務フラグ. */
            public static final Key HOUSE_PREPAID_BALANCE_INQ_BIZ_FLG = dealOutKey("HOUSEPREPAIDBALANCEINQBIZFLG");

            /** ハウスプリペイド-入金業務フラグ. */
            public static final Key HOUSE_PREPAID_DEPOSIT_BIZ_FLG = dealOutKey("HOUSEPREPAIDDEPOSITBIZFLG");

            /** ハウスプリペイド-入金取消業務フラグ. */
            public static final Key HOUSE_PREPAID_DEPOSIT_REV_BIZ_FLG = dealOutKey("HOUSEPREPAIDDEPOSITREVBIZFLG");

            /** ハウスプリペイド-利用業務フラグ. */
            public static final Key HOUSE_PREPAID_USE_BIZ_FLG = dealOutKey("HOUSEPREPAIDUSEBIZFLG");

            /** ハウスプリペイド-利用取消業務フラグ. */
            public static final Key HOUSE_PREPAID_USE_REV_BIZ_FLG = dealOutKey("HOUSEPREPAIDUSEREVBIZFLG");

            /** ハウスプリペイド-返品業務フラグ. */
            public static final Key HOUSE_PREPAID_RE_BIZ_FLG = dealOutKey("HOUSEPREPAIDREBIZFLG");

            /** ハウスプリペイド-一部返品業務フラグ. */
            public static final Key HOUSE_PREPAID_PART_RET_BIZ_FLG = dealOutKey("HOUSEPREPAIDPARTRETBIZFLG");

            /** ハウスプリペイド-返品取消業務フラグ. */
            public static final Key HOUSE_PREPAID_RE_REV_BIZ_FLG = dealOutKey("HOUSEPREPAIDREREVBIZFLG");

            /** ハウスプリペイド-クーポン付与業務フラグ. */
            public static final Key HOUSE_PREPAID_COUPON_BIZ_FLG = dealOutKey("HOUSEPREPAIDCOUPONBIZFLG");

            /** ハウスプリペイド-クーポン付与取消業務フラグ. */
            public static final Key HOUSE_PREPAID_COUPON_REV_BIZ_FLG = dealOutKey("HOUSEPREPAIDCOUPONREVBIZFLG");

            /** ハウスプリペイド-現金クーポン付与業務フラグ. */
            public static final Key HOUSE_PREPAID_CASH_COUPON_BIZ_FLG = dealOutKey("HOUSEPREPAIDCASHCOUPONBIZFLG");

            /** ハウスプリペイド-現金クーポン付与取消業務フラグ. */
            public static final Key HOUSE_PREPAID_CASH_COUPON_REV_BIZ_FLG =
                dealOutKey("HOUSEPREPAIDCASHCOUPONREVBIZFLG");

            /** ハウスプリペイド-ポイント現金付与業務フラグ. */
            public static final Key HOUSE_PREPAID_POINT_CASH_BIZ_FLG = dealOutKey("HOUSEPREPAIDPOINTCASHBIZFLG");

            /** ハウスプリペイド-ポイント付与業務フラグ. */
            public static final Key HOUSE_PREPAID_POINT_BIZ_FLG = dealOutKey("HOUSEPREPAIDPOINTBIZFLG");

            /** ハウスプリペイド-ポイント付与取消業務フラグ. */
            public static final Key HOUSE_PREPAID_POINT_REV_BIZ_FLG = dealOutKey("HOUSEPREPAIDPOINTREVBIZFLG");

            /** ハウスプリペイド-ポイント利用業務フラグ. */
            public static final Key HOUSE_PREPAID_POINT_USE_BIZ_FLG = dealOutKey("HOUSEPREPAIDPOINTUSEBIZFLG");

            /** ハウスプリペイド-ポイント利用取消業務フラグ. */
            public static final Key HOUSE_PREPAID_POINT_USE_REV_BIZ_FLG = dealOutKey("HOUSEPREPAIDPOINTUSEREVBIZFLG");

            /** ハウスプリペイド-クーポンバリュー取扱フラグ. */
            public static final Key HOUSE_PREPAID_COUPON_VALUE_USE_FLG = dealOutKey("HOUSEPREPAIDCOUPONVALUEUSEFLG");

            /** ハウスプリペイド-ポイントバリュー取扱フラグ. */
            public static final Key HOUSE_PREPAID_POINT_VALUE_USE_FLG = dealOutKey("HOUSEPREPAIDPOINTVALUEUSEFLG");

            /** Ponta-決済GW IPアドレス. */
            public static final Key PONTA_IP_ADDRESS = dealOutKey("PONTAIPADDRESS");

            /** Ponta-決済GW ポートNo.. */
            public static final Key PONTA_PORT_NO = dealOutKey("PONTAPORTNO");

            /** Ponta-利用開始日. */
            public static final Key PONTA_USE_START_DAY = dealOutKey("PONTAUSESTARTDAY");

            /** Ponta-利用停止日. */
            public static final Key PONTA_USE_END_DAY = dealOutKey("PONTAUSEENDDAY");

            /** Ponta-ポイント照会業務フラグ. */
            public static final Key PONTA_POINT_INQUIRE_BIZ_FLG = dealOutKey("PONTAPOINTINQUIREBIZFLG");

            /** Ponta-ポイント付与業務フラグ. */
            public static final Key PONTA_POINT_BIZ_FLG = dealOutKey("PONTAPOINTBIZFLG");

            /** Ponta-ポイント利用業務フラグ. */
            public static final Key PONTA_USE_POINT_BIZ_FLG = dealOutKey("PONTAUSEPOINTBIZFLG");

            /** Ponta-ポイント付与+利用業務フラグ. */
            public static final Key PONTA_POINT_USE_BIZ_FLG = dealOutKey("PONTAPOINTUSEBIZFLG");

            /** Ponta-ポイント付与キャンセル業務フラグ. */
            public static final Key PONTA_POINT_CANCEL_BIZ_FLG = dealOutKey("PONTAPOINTCANCELBIZFLG");

            /** Ponta-ポイント利用キャンセル業務フラグ. */
            public static final Key PONTA_USE_POINT_CANCEL_BIZ_FLG = dealOutKey("PONTAUSEPOINTCANCELBIZFLG");

            /** Ponta-ポイント付与+利用キャンセル業務フラグ. */
            public static final Key PONTA_POINT_UC_BIZ_FLG = dealOutKey("PONTAPOINTUCBIZFLG");

            /** 予備欄（設置）. */
            public static final Key OTHER2 = dealOutKey("OTHER2");

            /** 予備欄（日次）. */
            public static final Key OTHER3 = dealOutKey("OTHER3");

            // レジクーポン取得
            /** クーポン文言. */
            public static final Key COUPON_WORD = dealOutKey("COUPONWORD");

            /** クーポン画像. */
            public static final Key COUPON_IMAGE = dealOutKey("COUPONIMAGE");

            // phase3対応追加分

            /** NTPサーバーIPアドレス. */
            public static final Key NTP_IP_ADDRESS = dealOutKey("NTPIPADDRESS");
            /** 楽天ポイント利用フラグ. */
            public static final Key RAKTEN_USE_FLG = dealOutKey("RAKTENUSEFLG");
            /** dポイント利用フラグ. */
            public static final Key DPOINT_USE_FLG = dealOutKey("DPOINTUSEFLG");
            /** 決済手段コード利用フラグ１. */
            public static final Key PAYMENT_MEANS_USE_FLAG1 = dealOutKey("PAYMENTMEANSUSEFLAG1");
            /** 決済手段コード利用フラグ２. */
            public static final Key PAYMENT_MEANS_USE_FLAG2 = dealOutKey("PAYMENTMEANSUSEFLAG2");
            /** 決済手段コード利用フラグ３. */
            public static final Key PAYMENT_MEANS_USE_FLAG3 = dealOutKey("PAYMENTMEANSUSEFLAG3");
            /** 決済手段コード利用フラグ４. */
            public static final Key PAYMENT_MEANS_USE_FLAG4 = dealOutKey("PAYMENTMEANSUSEFLAG4");
            /** 決済手段コード利用フラグ５. */
            public static final Key PAYMENT_MEANS_USE_FLAG5 = dealOutKey("PAYMENTMEANSUSEFLAG5");
            /** 決済手段コード利用フラグ６. */
            public static final Key PAYMENT_MEANS_USE_FLAG6 = dealOutKey("PAYMENTMEANSUSEFLAG6");
            /** 決済手段コード利用フラグ７. */
            public static final Key PAYMENT_MEANS_USE_FLAG7 = dealOutKey("PAYMENTMEANSUSEFLAG7");
            /** 決済手段コード利用フラグ８. */
            public static final Key PAYMENT_MEANS_USE_FLAG8 = dealOutKey("PAYMENTMEANSUSEFLAG8");
            /** 決済手段コード利用フラグ９. */
            public static final Key PAYMENT_MEANS_USE_FLAG9 = dealOutKey("PAYMENTMEANSUSEFLAG9");
            /** 決済手段コード利用フラグ１０. */
            public static final Key PAYMENT_MEANS_USE_FLAG10 = dealOutKey("PAYMENTMEANSUSEFLAG10");
            /** 決済手段コード利用フラグ１１. */
            public static final Key PAYMENT_MEANS_USE_FLAG11 = dealOutKey("PAYMENTMEANSUSEFLAG11");
            /** 決済手段コード利用フラグ１２. */
            public static final Key PAYMENT_MEANS_USE_FLAG12 = dealOutKey("PAYMENTMEANSUSEFLAG12");
            /** 決済手段コード利用フラグ１３. */
            public static final Key PAYMENT_MEANS_USE_FLAG13 = dealOutKey("PAYMENTMEANSUSEFLAG13");
            /** 決済手段コード利用フラグ１４. */
            public static final Key PAYMENT_MEANS_USE_FLAG14 = dealOutKey("PAYMENTMEANSUSEFLAG14");
            /** 決済手段コード利用フラグ１５. */
            public static final Key PAYMENT_MEANS_USE_FLAG15 = dealOutKey("PAYMENTMEANSUSEFLAG15");
            /** 決済手段コード利用フラグ１６. */
            public static final Key PAYMENT_MEANS_USE_FLAG16 = dealOutKey("PAYMENTMEANSUSEFLAG16");
            /** 決済手段コード利用フラグ１７. */
            public static final Key PAYMENT_MEANS_USE_FLAG17 = dealOutKey("PAYMENTMEANSUSEFLAG17");
            /** 決済手段コード利用フラグ１８. */
            public static final Key PAYMENT_MEANS_USE_FLAG18 = dealOutKey("PAYMENTMEANSUSEFLAG18");
            /** 決済手段コード利用フラグ１９. */
            public static final Key PAYMENT_MEANS_USE_FLAG19 = dealOutKey("PAYMENTMEANSUSEFLAG19");
            /** 決済手段コード利用フラグ２０. */
            public static final Key PAYMENT_MEANS_USE_FLAG20 = dealOutKey("PAYMENTMEANSUSEFLAG20");
            /** 端末分類. */
            public static final Key TERMINAL_CATEGORY = dealOutKey("TERMINAL_CATEGORY");
            /** 加盟店業種コード. */
            public static final Key CREDIT_MBRSTORE_TYPE_CODE = dealOutKey("CREDITMBRSTORETYPECODE");
            /** 加盟店会社コード. */
            public static final Key CREDIT_MBRSTORE_COMP_CODE = dealOutKey("CREDITMBRSTORECOMPCODE");
            /** 店舗名（カナ）. */
            public static final Key STORE_NAME_KANA = dealOutKey("STORENAMEKANA");
            /** 店舗名. */
            public static final Key STORE_NAME = dealOutKey("STORENAME");
            /** 加盟店名称（カナ）. */
            public static final Key CREDIT_MEMBER_STORE_NAMEKANA = dealOutKey("CREDITMEMBERSTORENAMEKANA");

            //TODO Redmine#153 Key名が重複
//            /** 加盟店名称. */
//            public static final Key CREDIT_MEMBER_STORE_NAME = dealOutKey("CREDITMEMBERSTORENAME");
//            /** 加盟店電話番号. */
//            public static final Key CREDIT_PHONE_NO = dealOutKey("CREDITPHONENO");
            /** レシートメッセージ種別. */
            public static final Key RECEIPT_PRINT_MESSAGE_TYPE = dealOutKey("RECEIPTPRINTMESSAGETYPE");
            /** レシート出力種別. */
            public static final Key CREDIT_RECEIPT_PRINT_WAY = dealOutKey("CREDITRECEIPTPRINTWAY");

            //TODO Redmine#153 Key名が重複
//            /** 加盟店名（大文字英字）. */
//            public static final Key CREDIT_MEMBER_STORE_NAME = dealOutKey("CREDITMEMBERSTORENAME");
//            /** 所在地（大文字英字）. */
//            public static final Key CREDIT_PHONE_NO = dealOutKey("CREDITPHONENO");


            /** レシート出力種別. */
            public static final Key GINREN_RECEIPT_PRINT_WAY = dealOutKey("GINRENRECEIPTPRINTWAY");
            /** クレジットKID件数. */
            public static final Key CREDIT_KID_COUNT = dealOutKey("CREDITKIDCOUNT");
            /** KID. */
            public static final Key CREDIT_KID1 = dealOutKey("CREDITKID1");
            /** 被仕向会社コード. */
            public static final Key CREDIT_INDCCOMP_CODE1 = dealOutKey("CREDITINDCCOMPCODE1");
            /** レシート印字用カード会社名. */
            public static final Key CREDIT_RECEIPT_COMPANY_NAME1 = dealOutKey("CREDITRECEIPTCOMPANYNAME1");
            /** 売上件数. */
            public static final Key CREDIT_SALES_COUNT1 = dealOutKey("CREDITSALESCOUNT1");
            /** 売上金額. */
            public static final Key CREDIT_SALES_AMOUNT1 = dealOutKey("CREDITSALESAMOUNT1");
            /** 取消件数. */
            public static final Key CREDIT_CANCEL_COUNT1 = dealOutKey("CREDITCANCELCOUNT1");
            /** 取消金額. */
            public static final Key CREDIT_CANCEL_AMOUNT1 = dealOutKey("CREDITCANCELAMOUNT1");
            /** 返品件数. */
            public static final Key CREDIT_RETURN_COUNT1 = dealOutKey("CREDITRETURNCOUNT1");
            /** 返品金額. */
            public static final Key CREDIT_RETURN_AMOUNT1 = dealOutKey("CREDITRETURNAMOUNT1");
            /** 承認後売上件数. */
            public static final Key CREDIT_VOICE_SALES_COUNT1 = dealOutKey("CREDITVOICESALESCOUNT1");
            /** 承認後売上金額. */
            public static final Key CREDIT_VOICE_SALES_AMOUNT1 = dealOutKey("CREDITVOICESALESAMOUNT1");
            /** トータル売上件数. */
            public static final Key CREDIT_TOTAL_SALES_COUNT = dealOutKey("CREDITTOTALSALESCOUNT");
            /** トータル売上金額. */
            public static final Key CREDIT_TOTAL_SALES_AMOUNT = dealOutKey("CREDITTOTALSALESAMOUNT");
            /** トータル取消件数. */
            public static final Key CREDIT_TOTAL_CANCEL_COUNT = dealOutKey("CREDITTOTALCANCELCOUNT");
            /** トータル取消金額. */
            public static final Key CREDIT_TOTAL_CANCEL_AMOUNT = dealOutKey("CREDITTOTALCANCELAMOUNT");
            /** トータル返品件数. */
            public static final Key CREDIT_TOTAL_RETURN_COUNT = dealOutKey("CREDITTOTALRETURNCOUNT");
            /** トータル返品金額. */
            public static final Key CREDIT_TOTAL_RETURN_AMOUNT = dealOutKey("CREDITTOTALRETURNAMOUNT");
            /** トータル承認後売上件数. */
            public static final Key CREDIT_TOTAL_VOICE_SALES_COUNT = dealOutKey("CREDITTOTALVOICESALESCOUNT");
            /** トータル承認後売上金額. */
            public static final Key CREDIT_TOTAL_VOICE_SALES_AMOUNT = dealOutKey("CREDITTOTALVOICESALESAMOUNT");
            /** 銀聯KID件数. */
            public static final Key GINREN_KID_COUNT = dealOutKey("GINRENKIDCOUNT");
            /** KID. */
            public static final Key GINREN_KID1 = dealOutKey("GINRENKID1");
            /** 被仕向会社コード. */
            public static final Key GINREN_INDCCOMP_CODE1 = dealOutKey("GINRENINDCCOMPCODE1");
            /** レシート印字用カード会社名. */
            public static final Key GINREN_RECEIPT_COMPANY_NAME1 = dealOutKey("GINRENRECEIPTCOMPANYNAME1");
            /** 売上件数. */
            public static final Key GINREN_SALES_COUNT1 = dealOutKey("GINRENSALESCOUNT1");
            /** 売上金額. */
            public static final Key GINREN_SALES_AMOUNT1 = dealOutKey("GINRENSALESAMOUNT1");
            /** 取消件数. */
            public static final Key GINREN_CANCEL_COUNT1 = dealOutKey("GINRENCANCELCOUNT1");
            /** 取消金額. */
            public static final Key GINREN_CANCEL_AMOUNT1 = dealOutKey("GINRENCANCELAMOUNT1");
            /** トータル売上件数. */
            public static final Key GINREN_TOTAL_SALES_COUNT = dealOutKey("GINRENTOTALSALESCOUNT");
            /** トータル売上金額. */
            public static final Key GINREN_TOTAL_SALES_AMOUNT = dealOutKey("GINRENTOTALSALESAMOUNT");
            /** トータル取消件数. */
            public static final Key GINREN_TOTAL_CANCEL_COUNT = dealOutKey("GINRENTOTALCANCELCOUNT");
            /** トータル取消金額. */
            public static final Key GINREN_TOTAL_CANCEL_AMOUNT = dealOutKey("GINRENTOTALCANCELAMOUNT");

            // phase3対応追加分 - ポイント
            /** Pontaレシート出力種別. */
            public static final Key PONTA_RECEIPT_PRINTWAY = dealOutKey("PONTARECEIPTPRINTWAY");
            /** Pontaポイントレート. */
            public static final Key PONTA_POINT_RATE = dealOutKey("PONTAPOINTRATE");
            /** Pontaポイント利用単位. */
            public static final Key PONTA_POINT_USE_UNIT = dealOutKey("PONTAPOINTUSEUNIT");
            /** Ponta金額上限. */
            public static final Key PONTA_LIMIT_AMOUNT = dealOutKey("PONTALIMITAMOUNT");
            /** Ponta消費税率. */
            public static final Key PONTA_TAX_RATE = dealOutKey("PONTATAXRATE");
            /** Ponta税端数処理. */
            public static final Key PONTA_TAX_ROUND = dealOutKey("PONTATAXROUND");
            /** Pontaキャンペーン倍率. */
            public static final Key PONTA_CAMPAIGN_MULTIPLE1 = dealOutKey("PONTACAMPAIGNMULTIPLE1");
            /** Pontaキャンペーン倍率種別. */
            public static final Key PONTA_CAMPAIGN_RATE_TYPE = dealOutKey("PONTACAMPAIGNRATETYPE");
            /** Pontaキャンペーン取扱フラグ. */
            public static final Key PONTA_CAMPAIGN_FLG = dealOutKey("PONTACAMPAIGNFLG");
            /** Pontaキャンペーン倍率適用開始日. */
            public static final Key PONTA_CAMPAIGN_PERIOD_FROM1 = dealOutKey("PONTACAMPAIGNPERIODFROM1");
            /** Pontaキャンペーン倍率適用終了日. */
            public static final Key PONTA_CAMPAIGN_PERIODTO1 = dealOutKey("PONTACAMPAIGNPERIODTO1");
            /** Ponta税率(新）. */
            public static final Key PONTA_TAX_NEW = dealOutKey("PONTATAXNEW");
            /** Ponta税率(新）適用開始日. */
            public static final Key PONTA_TAX_NEW_DAY = dealOutKey("PONTATAXNEWDAY");
            /** dポイントGW IPアドレス. */
            public static final Key DPOINT_IP_ADDRESS = dealOutKey("DPOINTIPADDRESS");
            /** dポイントGW ポートNo.. */
            public static final Key DPOINT_PORT_NO = dealOutKey("DPOINTPORTNO");
            /** dポイント利用開始日. */
            public static final Key DPOINT_USE_STARTDAY = dealOutKey("DPOINTUSESTARTDAY");
            /** dポイント利用停止日. */
            public static final Key DPOINT_USE_ENDDAY = dealOutKey("DPOINTUSEENDDAY");
            /** dポイントレシート出力種別. */
            public static final Key DPOINT_RECEIPT_PRINT_WAY = dealOutKey("DPOINTRECEIPTPRINTWAY");
            /** 残高照会業務フラグ. */
            public static final Key DPOINT_POINT_INQUIRE_BIZFLG = dealOutKey("DPOINTPOINTINQUIREBIZFLG");
            /** 加算業務フラグ. */
            public static final Key DPOINT_POINT_BIZFLG = dealOutKey("DPOINTPOINTBIZFLG");
            /** 利用業務フラグ. */
            public static final Key DPOINT_USE_POINT_BIZFLG = dealOutKey("DPOINTUSEPOINTBIZFLG");
            /** 加算取消業務フラグ. */
            public static final Key DPOINT_POINT_CANCEL_BIZFLG = dealOutKey("DPOINTPOINTCANCELBIZFLG");
            /** 利用取消業務フラグ. */
            public static final Key DPOINT_USE_POINT_CANCEL_BIZFLG = dealOutKey("DPOINTUSEPOINTCANCELBIZFLG");
            /** dポイントポイントレート. */
            public static final Key DPOINT_POINT_RATE = dealOutKey("DPOINTPOINTRATE");
            /** dポイントポイント利用単位. */
            public static final Key DPOINT_POINT_USE_UNIT = dealOutKey("DPOINTPOINTUSEUNIT");
            /** dポイント金額上限. */
            public static final Key DPOINT_LIMIT_AMOUNT = dealOutKey("DPOINTLIMITAMOUNT");
            /** dポイント消費税率. */
            public static final Key DPOINT_TAX_RATE = dealOutKey("DPOINTTAXRATE");
            /** dポイント税端数処理. */
            public static final Key DPOINT_TAX_ROUND = dealOutKey("DPOINTTAXROUND");
            /** dポイントキャンペーン倍率. */
            public static final Key DPOINT_CAMPAIGN_MULTIPLE1 = dealOutKey("DPOINTCAMPAIGNMULTIPLE1");
            /** dポイントキャンペーン倍率種別. */
            public static final Key DPOINT_CAMPAIGN_RATE_TYPE = dealOutKey("DPOINTCAMPAIGNRATETYPE");
            /** dポイントキャンペーン取扱フラグ. */
            public static final Key DPOINT_CAMPAIGN_FLG = dealOutKey("DPOINTCAMPAIGNFLG");
            /** dポイントキャンペーン倍率適用開始日. */
            public static final Key DPOINT_CAMPAIGN_PERIOD_FROM1 = dealOutKey("DPOINTCAMPAIGNPERIODFROM1");
            /** dポイントキャンペーン倍率適用終了日. */
            public static final Key DPOINT_CAMPAIGN_PERIOD_TO1 = dealOutKey("DPOINTCAMPAIGNPERIODTO1");
            /** dポイント税率(新）. */
            public static final Key DPOINT_TAX_NEW = dealOutKey("DPOINTTAXNEW");
            /** dポイント税率(新）適用開始日. */
            public static final Key DPOINT_TAX_NEW_DAY = dealOutKey("DPOINTTAXNEWDAY");
            /** 返品件数. */
            public static final Key CREDITRETURNCOUNT1 = dealOutKey("CREDIT_RETURN_COUNT1");
            /** 返品金額. */
            public static final Key CREDITRETURNAMOUNT1 = dealOutKey("CREDIT_RETURN_AMOUNT1");
            /** 承認後売上件数. */
            public static final Key CREDITVOICESALESCOUNT1 = dealOutKey("CREDIT_VOICE_SALES_COUNT1");
            /** 承認後売上金額. */
            public static final Key CREDITVOICESALESAMOUNT1 = dealOutKey("CREDIT_VOICE_SALES_AMOUNT1");
            /** トータル売上件数. */
            public static final Key CREDITTOTALSALESCOUNT = dealOutKey("CREDIT_TOTAL_SALES_COUNT");
            /** トータル売上金額. */
            public static final Key CREDITTOTALSALESAMOUNT = dealOutKey("CREDIT_TOTAL_SALES_AMOUNT");
            /** トータル取消件数. */
            public static final Key CREDITTOTALCANCELCOUNT = dealOutKey("CREDIT_TOTAL_CANCEL_COUNT");
            /** トータル取消金額. */
            public static final Key CREDITTOTALCANCELAMOUNT = dealOutKey("CREDIT_TOTAL_CANCEL_AMOUNT");
            /** トータル返品件数. */
            public static final Key CREDITTOTALRETURNCOUNT = dealOutKey("CREDIT_TOTAL_RETURN_COUNT");
            /** トータル返品金額. */
            public static final Key CREDITTOTALRETURNAMOUNT = dealOutKey("CREDIT_TOTAL_RETURN_AMOUNT");
            /** トータル承認後売上件数. */
            public static final Key CREDITTOTALVOICESALESCOUNT = dealOutKey("CREDIT_TOTAL_VOICE_SALES_COUNT");
            /** トータル承認後売上金額. */
            public static final Key CREDITTOTALVOICESALESAMOUNT = dealOutKey("CREDIT_TOTAL_VOICE_SALES_AMOUNT");
            /** 銀聯KID件数. */
            public static final Key GINRENKIDCOUNT = dealOutKey("GINREN_KID_COUNT");
            /** KID. */
            public static final Key GINRENKID1 = dealOutKey("GINREN_KID1");
            /** 被仕向会社コード. */
            public static final Key GINRENINDCCOMPCODE1 = dealOutKey("GINREN_INDC_COMPCODE1");
            /** レシート印字用カード会社名. */
            public static final Key GINRENRECEIPTCOMPANYNAME1 = dealOutKey("GINREN_RECEIPT_COMPANY_NAME1");
            /** 売上件数. */
            public static final Key GINRENSALESCOUNT1 = dealOutKey("GINREN_SALES_COUNT1");
            /** 売上金額. */
            public static final Key GINRENSALESAMOUNT1 = dealOutKey("GINREN_SALES_AMOUNT1");
            /** 取消件数. */
            public static final Key GINRENCANCELCOUNT1 = dealOutKey("GINREN_CANCEL_COUNT1");
            /** 取消金額. */
            public static final Key GINRENCANCELAMOUNT1 = dealOutKey("GINREN_CANCEL_AMOUNT1");
            /** トータル売上件数. */
            public static final Key GINRENTOTALSALESCOUNT = dealOutKey("GINREN_TOTAL_SALES_COUNT");
            /** トータル売上金額. */
            public static final Key GINRENTOTALSALESAMOUNT = dealOutKey("GINREN_TOTAL_SALES_AMOUNT");
            /** トータル取消件数. */
            public static final Key GINRENTOTALCANCELCOUNT = dealOutKey("GINREN_TOTAL_CANCEL_COUNT");
            /** トータル取消金額. */
            public static final Key GINRENTOTALCANCELAMOUNT = dealOutKey("GINREN_TOTAL_CANCEL_AMOUNT");


            /**
             * <p>
             * privateコンストラクタ。
             * </p>
             *
             * @author d317450
             *
             * @param text キー名
             */
            private DealOut(final String text) {
                super(text);
            }

            /**
             * <p>
             * 決済共通レスポンスからすべてのレスポンスをMapで取得する。
             * </p>
             *
             * @author d317450
             *
             * @param paymentResponse 決済共通レスポンス
             * @return レスポンスマップ
             */
            public static Map<PaymentResponse.Key, String> entry(PaymentResponse paymentResponse) {
                return entry(DEAL_OUT_KEY_MAP, paymentResponse);
            }

            /**
             * <p>
             * Keyを生成する。
             * </p>
             *
             * @author d317450
             *
             * @param text キー名
             * @return Keyインスタンス
             */
            private static DealOut dealOutKey(String text) {
                // Key生成
                DealOut key = new DealOut(text);
                // Mapに追加する
                DEAL_OUT_KEY_MAP.put(key.name(), key);

                return key;
            }
        }

        /**
         * <p>
         * 取引外決済共通レスポンスパラメータ名定義。
         * </p>
         *
         * @author cc19360
         */
        public static class DealOut2 extends Common {
            /** キー名→列挙値マップ。 */
            private static final Map<String, PaymentResponse.Key> DEAL_OUT_KEY_MAP = new HashMap<>(COMMON_KEY_MAP);

            // 共通
            /** 結果コード。 */
            public static final Key IDENTIFICATIONCODE = dealOut2Key("IDENTIFICATIONCODE");

            /** センタ処理時刻. */
            public static final Key CENTER_PROC_TIME = dealOut2Key("CENTERPROCTIME");

            /** 被仕向会社名称. */
            public static final Key INDCCOMPNAME = dealOut2Key("INDCCOMPNAME");

            // 日計
            /** 日計報告日時. */
            public static final Key DAILY_ACCOUNT_REPORT_DATE = dealOut2Key("DAILYACCOUNTREPORTDATE");

            /** 日計開始日時(FROM). */
            public static final Key DAILY_ACCOUNT_START_DATE = dealOut2Key("DAILYACCOUNTSTARTDATE");

            /** 日計終了日時(TO). */
            public static final Key DAILY_ACCOUNT_FINAL_DATE = dealOut2Key("DAILYACCOUNTFINALDATE");

            /** クレジットカード売上合計件数. */
            public static final Key CREDIT_CARD_SALES_TOTAL_COUNT = dealOut2Key("CREDITCARDSALESTOTALCOUNT");

            /** クレジットカード売上取消合計件数. */
            public static final Key CREDIT_CARD_SALES_CANCEL_TOTAL_COUNT =
                dealOut2Key("CREDITCARDSALESCANCELTOTALCOUNT");

            /** クレジットカード返品合計件数. */
            public static final Key CREDIT_CARD_RETURN_TOTAL_COUNT = dealOut2Key("CREDITCARDRETURNTOTALCOUNT");

            /** クレジットカードオーソリ予約合計件数. */
            public static final Key CREDIT_CARD_AUTH_RESERVATION_TOTAL_COUNT =
                dealOut2Key("CREDITCARDAUTHRESERVATIONTOTALCOUNT");

            /** クレジットカードオーソリ予約取消合計件数. */
            public static final Key CREDIT_CARD_AUTH_RESERVATION_CANCEL_TOTAL_COUNT =
                dealOut2Key("CREDITCARDAUTHRESERVATIONCANCELTOTALCOUNT");

            /** クレジットカード承認後売上合計件数. */
            public static final Key CREDIT_CARD_APPROVAL_SALES_TOTAL_COUNT =
                dealOut2Key("CREDITCARDAPPROVALSALESTOTALCOUNT");

            /** クレジットカード承認後売上取消合計件数. */
            public static final Key CREDIT_CARD_APPROVAL_SALES_CANCEL_TOTAL_COUNT =
                dealOut2Key("CREDITCARDAPPROVALSALESCANCELTOTALCOUNT");

            /** クレジットカード売上合計金額. */
            public static final Key CREDIT_CARD_SALES_TOTAL_AMOUNT = dealOut2Key("CREDITCARDSALESTOTALAMOUNT");

            /** クレジットカード売上取消合計金額. */
            public static final Key CREDIT_CARD_SALES_CANCEL_TOTAL_AMOUNT =
                dealOut2Key("CREDITCARDSALESCANCELTOTALAMOUNT");

            /** クレジットカード返品合計金額. */
            public static final Key CREDIT_CARD_RETURN_TOTAL_AMOUNT = dealOut2Key("CREDITCARDRETURNTOTALAMOUNT");

            /** クレジットカードオーソリ予約合計金額. */
            public static final Key CREDIT_CARD_AUTH_RESERVATION_TOTAL_AMOUNT =
                dealOut2Key("CREDITCARDAUTHRESERVATIONTOTALAMOUNT");

            /** クレジットカードオーソリ予約取消合計金額. */
            public static final Key CREDIT_CARD_AUTH_RESERVATION_CANCEL_TOTAL_AMOUNT =
                dealOut2Key("CREDITCARDAUTHRESERVATIONCANCELTOTALAMOUNT");

            /** クレジットカード承認後売上合計金額. */
            public static final Key CREDIT_CARD_APPROVAL_SALES_TOTAL_AMOUNT =
                dealOut2Key("CREDITCARDAPPROVALSALESTOTALAMOUNT");

            /** クレジットカード承認後売上取消合計金額. */
            public static final Key CREDIT_CARD_APPROVAL_SALES_CANCEL_TOTAL_AMOUNT =
                dealOut2Key("CREDITCARDAPPROVALSALESCANCELTOTALAMOUNT");

            /** 銀聯売上 合計件数. */
            public static final Key GINREN_SALES_TOTAL_COUNT = dealOut2Key("GINRENSALESTOTALCOUNT");

            /** 銀聯取消 合計件数. */
            public static final Key GINREN_SALES_CANCEL_TOTAL_COUNT = dealOut2Key("GINRENSALESCANCELTOTALCOUNT");

            /** 銀聯売上 合計金額. */
            public static final Key GINREN_SALES_TOTAL_AMOUNT = dealOut2Key("GINRENSALESTOTALAMOUNT");

            /** 銀聯取消 合計金額. */
            public static final Key GINREN_SALES_CANCEL_TOTAL_AMOUNT = dealOut2Key("GINRENSALESCANCELTOTALAMOUNT");

            /** 予備欄. */
            public static final Key OTHER1 = dealOut2Key("OTHER1");

            // 疎通確認
            /** 端末利用開始日. */
            public static final Key USE_START_DAY = dealOut2Key("USESTARTDAY");

            /** 端末利用停止日. */
            public static final Key USE_END_DAY = dealOut2Key("USEENDDAY");

            /** クレジット利用フラグ. */
            public static final Key CREDIT_USE_FLG = dealOut2Key("CREDITUSEFLG");

            /** 銀聯利用フラグ. */
            public static final Key GINREN_USE_FLG = dealOut2Key("GINRENUSEFLG");

            /** ハウスポイント利用フラグ. */
            public static final Key HOUSE_POINT_USE_FLG = dealOut2Key("HOUSEPOINTUSEFLG");

            /** ハウスプリペイド利用フラグ. */
            public static final Key HOUSE_PREPAID_USE_FLG = dealOut2Key("HOUSEPREPAIDUSEFLG");

            /** Ponta利用フラグ. */
            public static final Key PONTA_USE_FLG = dealOut2Key("PONTAUSEFLG");

            /** クーポン利用フラグ. */
            public static final Key COUPON_USE_FLG = dealOut2Key("COUPONUSEFLG");

            /** 端末形態. */
            public static final Key TERMINAL_MOBILE = dealOut2Key("TERMINALMOBILE");

            /** 決済連動利用フラグ. */
            public static final Key PAYMENT_LINK_USE_FLG = dealOut2Key("PAYMENTLINKUSEFLG");

            /** クレジット-決済GW IPアドレス. */
            public static final Key CREDIT_IP_ADDRESS = dealOut2Key("CREDITIPADDRESS");

            /** クレジット-決済GW ポートNo.. */
            public static final Key CREDIT_PORT_NO = dealOut2Key("CREDITPORTNO");

            /** クレジット-利用開始日. */
            public static final Key CREDIT_USE_START_DAY = dealOut2Key("CREDITUSESTARTDAY");

            /** クレジット-利用停止日. */
            public static final Key CREDIT_USE_END_DAY = dealOut2Key("CREDITUSEENDDAY");

            /** クレジット-加盟店業種コード. */
            public static final Key CREDIT_MBR_STORE_TYPE_CODE = dealOut2Key("CREDITMBRSTORETYPECODE");

            /** クレジット-加盟店会社コード. */
            public static final Key CREDIT_MBR_STORE_COMP_CODE = dealOut2Key("CREDITMBRSTORECOMPCODE");

            /** クレジット-加盟店端末番号. */
            public static final Key CREDIT_MBR_STORE_TERM_NO = dealOut2Key("CREDITMBRSTORETERMNO");

            /** クレジット-加盟店番号. */
            public static final Key CREDIT_MBR_STORE_NO = dealOut2Key("CREDITMBRSTORENO");

            /** クレジット-加盟店名称（カナ）. */
            public static final Key CREDIT_MEMBER_STORE_NAME_KANA = dealOut2Key("CREDITMEMBERSTORENAMEKANA");

            /** クレジット-商品コード. */
            public static final Key CREDIT_CMDT_CODE = dealOut2Key("CREDITCMDTCODE");

            /** クレジット-加盟店名（大文字英字）. */
            public static final Key CREDIT_MEMBER_STORE_NAME_ENGLISH = dealOut2Key("CREDITMEMBERSTORENAMEENGLISH");

            /** クレジット-所在地（大文字英字）. */
            public static final Key CREDIT_ADDRESS_ENGLISH = dealOut2Key("CREDITADDRESSENGLISH");

            /** クレジット-加盟店名称. */
            public static final Key CREDIT_MEMBER_STORE_NAME = dealOut2Key("CREDITMEMBERSTORENAME");

            /** クレジット-加盟店電話番号. */
            public static final Key CREDIT_PHONE_NO = dealOut2Key("CREDITPHONENO");

            /** クレジット-業務サブコード. */
            public static final Key CREDIT_BIZ_SUB_CD = dealOut2Key("CREDITBIZSUBCD");

            /** クレジット-セキュリティコード入力画面. */
            public static final Key CREDIT_SECURITY_CD_INPUT = dealOut2Key("CREDITSECURITYCDINPUT");

            /** クレジット-商品コード入力画面. */
            public static final Key CREDIT_ITEM_CD_INPUT = dealOut2Key("CREDITITEMCDINPUT");

            /** クレジット-税その他入力画面. */
            public static final Key CREDIT_TAX_OTHER_INPUT = dealOut2Key("CREDITTAXOTHERINPUT");

            /** クレジット-KID入力画面. */
            public static final Key CREDIT_KID_INPUT = dealOut2Key("CREDITKIDINPUT");

            /** クレジット-支払区分「一括」. */
            public static final Key CREDIT_PAYMENT_LUMP = dealOut2Key("CREDITPAYMENTLUMP");

            /** クレジット-支払区分「ﾎﾞｰﾅｽ一括」. */
            public static final Key CREDIT_PAYMENT_BONUS_LUMP = dealOut2Key("CREDITPAYMENTBONUSLUMP");

            /** クレジット-支払区分「ﾎﾞｰﾅｽ回数指定」. */
            public static final Key CREDIT_PAYMENT_BONUS = dealOut2Key("CREDITPAYMENTBONUS");

            /** クレジット-支払区分「ﾎﾞｰﾅｽ月指定」. */
            public static final Key CREDIT_PAYMENT_BONUS_MONTH = dealOut2Key("CREDITPAYMENTBONUSMONTH");

            /** クレジット-支払区分「ﾎﾞｰﾅｽ複数月」. */
            public static final Key CREDIT_PAYMENT_BONUS_MONTHS = dealOut2Key("CREDITPAYMENTBONUSMONTHS");

            /** クレジット-支払区分「ﾎﾞｰﾅｽ複数月・金額指定」. */
            public static final Key CREDIT_PAYMENT_BONUS_MONTHS_AMT = dealOut2Key("CREDITPAYMENTBONUSMONTHSAMT");

            /** クレジット-支払区分「ﾎﾞｰﾅｽ併用（開始月、金額指定）」. */
            public static final Key CREDIT_PAY_BONUS_COMB_AMT = dealOut2Key("CREDITPAYBONUSCOMBAMT");

            /** クレジット-支払区分「ﾎﾞｰﾅｽ併用（開始月、回数、ﾎﾞｰﾅｽ金額指定）」. */
            public static final Key CREDIT_PAY_BONUS_COMB_BONUS_AMT = dealOut2Key("CREDITPAYBONUSCOMBBONUSAMT");

            /** クレジット-支払区分「ﾎﾞｰﾅｽ併用（開始月、回数、複数月指定）」. */
            public static final Key CREDIT_PAY_BONUS_COMB_MONTHS = dealOut2Key("CREDITPAYBONUSCOMBMONTHS");

            /** クレジット-支払区分「ﾎﾞｰﾅｽ併用（開始月、回数、複数月、金額指定）」. */
            public static final Key CREDIT_PAY_BONUS_COMB_MONTHS_AMT = dealOut2Key("CREDITPAYBONUSCOMBMONTHSAMT");

            /** クレジット-支払区分「分割（開始月、回数指定）」. */
            public static final Key CREDIT_PAYMENT_INST = dealOut2Key("CREDITPAYMENTINST");

            /** クレジット-支払区分「分割（開始月、回数、金額指定）」. */
            public static final Key CREDIT_PAYMENT_INST_AMT = dealOut2Key("CREDITPAYMENTINSTAMT");

            /** クレジット-支払区分「分割（開始月、回数、初回金額指定）」. */
            public static final Key CREDIT_PAYMENT_INST_FIRST_AMT = dealOut2Key("CREDITPAYMENTINSTFIRSTAMT");

            /** クレジット-支払区分「分割2回（開始月、回数指定）」. */
            public static final Key CREDIT_PAYMENT_INST_TWICE = dealOut2Key("CREDITPAYMENTINSTTWICE");

            /** クレジット-支払区分「リボ」. */
            public static final Key CREDIT_PAYMENT_REVO = dealOut2Key("CREDITPAYMENTREVO");

            /** クレジット-クレジットカード（MS）. */
            public static final Key CREDIT_CARD_MS = dealOut2Key("CREDITCARDMS");

            /** クレジット-クレジットカード（IC）. */
            public static final Key CREDIT_CARD_IC = dealOut2Key("CREDITCARDIC");

            /** クレジット-PINバイパス. */
            public static final Key CREDIT_PIN_BYPASS = dealOut2Key("CREDITPINBYPASS");

            /** 銀聯-決済GW IPアドレス. */
            public static final Key GINREN_IP_ADDRESS = dealOut2Key("GINRENIPADDRESS");

            /** 銀聯-決済GW ポートNo.. */
            public static final Key GINREN_PORT_NO = dealOut2Key("GINRENPORTNO");

            /** 銀聯-利用開始日. */
            public static final Key GINREN_USE_START_DAY = dealOut2Key("GINRENUSESTARTDAY");

            /** 銀聯-利用停止日. */
            public static final Key GINREN_USE_END_DAY = dealOut2Key("GINRENUSEENDDAY");

            /** ハウスポイント-決済GW IPアドレス. */
            public static final Key HOUSE_POINT_IP_ADDRESS = dealOut2Key("HOUSEPOINTIPADDRESS");

            /** ハウスポイント-決済GW ポートNo.. */
            public static final Key HOUSE_POINT_PORT_NO = dealOut2Key("HOUSEPOINTPORTNO");

            /** ハウスポイント-利用開始日. */
            public static final Key HOUSE_POINT_USE_START_DAY = dealOut2Key("HOUSEPOINTUSESTARTDAY");

            /** ハウスポイント-利用停止日. */
            public static final Key HOUSE_POINT_USE_END_DAY = dealOut2Key("HOUSEPOINTUSEENDDAY");

            /** ハウスポイント-ポイント付与業務フラグ. */
            public static final Key HOUSE_POINT_POINT_BIZ_FLG = dealOut2Key("HOUSEPOINTPOINTBIZFLG");

            /** ハウスポイント-ポイント付与取消業務フラグ. */
            public static final Key HOUSE_POINT_POINT_REV_BIZ_FLG = dealOut2Key("HOUSEPOINTPOINTREVBIZFLG");

            /** ハウスポイント-ポイント加算業務フラグ. */
            public static final Key HOUSE_POINT_POINT_ADD_BIZ_FLG = dealOut2Key("HOUSEPOINTPOINTADDBIZFLG");

            /** ハウスポイント-ポイント加算取消業務フラグ. */
            public static final Key HOUSE_POINT_POINT_ADD_REV_BIZ_FLG = dealOut2Key("HOUSEPOINTPOINTADDREVBIZFLG");

            /** ハウスポイント-ポイント減算業務フラグ. */
            public static final Key HOUSE_POINT_POINT_REDUCE_BIZ_FLG = dealOut2Key("HOUSEPOINTPOINTREDUCEBIZFLG");

            /** ハウスポイント-ポイント減算取消業務フラグ. */
            public static final Key HOUSE_POINT_POINT_RE_REV_BIZ_FLG = dealOut2Key("HOUSEPOINTPOINTREREVBIZFLG");

            /** ハウスポイント-ポイント利用業務フラグ. */
            public static final Key HOUSE_POINT_POINT_USE_BIZ_FLG = dealOut2Key("HOUSEPOINTPOINTUSEBIZFLG");

            /** ハウスポイント-ポイント利用取消業務フラグ. */
            public static final Key HOUSE_POINT_POINT_USE_REV_BIZ_FLG = dealOut2Key("HOUSEPOINTPOINTUSEREVBIZFLG");

            /** ハウスポイント-照会業務フラグ. */
            public static final Key HOUSE_POINT_INQUIRE_BIZ_FLG = dealOut2Key("HOUSEPOINTINQUIREBIZFLG");

            /** ハウスポイント-返品（金額）業務フラグ. */
            public static final Key HOUSE_POINT_RET_POINT_BIZ_FLG = dealOut2Key("HOUSEPOINTRETPOINTBIZFLG");

            /** ハウスポイント-返品（金額）取消業務フラグ. */
            public static final Key HOUSE_POINT_RET_POINT_REV_BIZ_FLG = dealOut2Key("HOUSEPOINTRETPOINTREVBIZFLG");

            /** ハウスポイント-返品（ポイント）業務フラグ. */
            public static final Key HOUSE_POINT_RET_AMOUNT_BIZ_FLG = dealOut2Key("HOUSEPOINTRETAMOUNTBIZFLG");

            /** ハウスポイント-返品（ポイント）取消業務フラグ. */
            public static final Key HOUSE_POINT_RET_AMOUNT_REV_BIZ_FLG = dealOut2Key("HOUSEPOINTRETAMOUNTREVBIZFLG");

            /** ハウスポイント-来店ポイント業務フラグ. */
            public static final Key HOUSE_POINT_VISIT_POINT_BIZ_FLG = dealOut2Key("HOUSEPOINTVISITPOINTBIZFLG");

            /** ハウスポイント-来店ポイント取消業務フラグ. */
            public static final Key HOUSE_POINT_VISIT_POINT_REV_BIZ_FLG = dealOut2Key("HOUSEPOINTVISITPOINTREVBIZFLG");

            /** ハウスポイント-会員状態参照業務フラグ. */
            public static final Key HOUSE_POINT_MEM_STATUS_INQ_BIZ_FLG = dealOut2Key("HOUSEPOINTMEMSTATUSINQBIZFLG");

            /** ハウスポイント-会員情報照会業務フラグ. */
            public static final Key HOUSE_POINT_MEM_INFO_INQ_BIZ_FLG = dealOut2Key("HOUSEPOINTMEMINFOINQBIZFLG");

            /** ハウスプリペイド-決済GW IPアドレス. */
            public static final Key HOUSE_PREPAID_IP_ADDRESS = dealOut2Key("HOUSEPREPAIDIPADDRESS");

            /** ハウスプリペイド-決済GW ポートNo.. */
            public static final Key HOUSE_PREPAID_PORT_NO = dealOut2Key("HOUSEPREPAIDPORTNO");

            /** ハウスプリペイド-利用開始日. */
            public static final Key HOUSE_PREPAID_USE_START_DAY = dealOut2Key("HOUSEPREPAIDUSESTARTDAY");

            /** ハウスプリペイド-利用停止日. */
            public static final Key HOUSE_PREPAID_USE_END_DAY = dealOut2Key("HOUSEPREPAIDUSEENDDAY");

            /** ハウスプリペイド-POS番号入力有無フラグ. */
            public static final Key HOUSE_PREPAID_POS_NO_INPUT_FLG = dealOut2Key("HOUSEPREPAIDPOSNOINPUTFLG");

            /** ハウスプリペイド-残高照会業務フラグ. */
            public static final Key HOUSE_PREPAID_BALANCE_INQ_BIZ_FLG = dealOut2Key("HOUSEPREPAIDBALANCEINQBIZFLG");

            /** ハウスプリペイド-入金業務フラグ. */
            public static final Key HOUSE_PREPAID_DEPOSIT_BIZ_FLG = dealOut2Key("HOUSEPREPAIDDEPOSITBIZFLG");

            /** ハウスプリペイド-入金取消業務フラグ. */
            public static final Key HOUSE_PREPAID_DEPOSIT_REV_BIZ_FLG = dealOut2Key("HOUSEPREPAIDDEPOSITREVBIZFLG");

            /** ハウスプリペイド-利用業務フラグ. */
            public static final Key HOUSE_PREPAID_USE_BIZ_FLG = dealOut2Key("HOUSEPREPAIDUSEBIZFLG");

            /** ハウスプリペイド-利用取消業務フラグ. */
            public static final Key HOUSE_PREPAID_USE_REV_BIZ_FLG = dealOut2Key("HOUSEPREPAIDUSEREVBIZFLG");

            /** ハウスプリペイド-返品業務フラグ. */
            public static final Key HOUSE_PREPAID_RE_BIZ_FLG = dealOut2Key("HOUSEPREPAIDREBIZFLG");

            /** ハウスプリペイド-一部返品業務フラグ. */
            public static final Key HOUSE_PREPAID_PART_RET_BIZ_FLG = dealOut2Key("HOUSEPREPAIDPARTRETBIZFLG");

            /** ハウスプリペイド-返品取消業務フラグ. */
            public static final Key HOUSE_PREPAID_RE_REV_BIZ_FLG = dealOut2Key("HOUSEPREPAIDREREVBIZFLG");

            /** ハウスプリペイド-クーポン付与業務フラグ. */
            public static final Key HOUSE_PREPAID_COUPON_BIZ_FLG = dealOut2Key("HOUSEPREPAIDCOUPONBIZFLG");

            /** ハウスプリペイド-クーポン付与取消業務フラグ. */
            public static final Key HOUSE_PREPAID_COUPON_REV_BIZ_FLG = dealOut2Key("HOUSEPREPAIDCOUPONREVBIZFLG");

            /** ハウスプリペイド-現金クーポン付与業務フラグ. */
            public static final Key HOUSE_PREPAID_CASH_COUPON_BIZ_FLG = dealOut2Key("HOUSEPREPAIDCASHCOUPONBIZFLG");

            /** ハウスプリペイド-現金クーポン付与取消業務フラグ. */
            public static final Key HOUSE_PREPAID_CASH_COUPON_REV_BIZ_FLG =
                dealOut2Key("HOUSEPREPAIDCASHCOUPONREVBIZFLG");

            /** ハウスプリペイド-ポイント現金付与業務フラグ. */
            public static final Key HOUSE_PREPAID_POINT_CASH_BIZ_FLG = dealOut2Key("HOUSEPREPAIDPOINTCASHBIZFLG");

            /** ハウスプリペイド-ポイント付与業務フラグ. */
            public static final Key HOUSE_PREPAID_POINT_BIZ_FLG = dealOut2Key("HOUSEPREPAIDPOINTBIZFLG");

            /** ハウスプリペイド-ポイント付与取消業務フラグ. */
            public static final Key HOUSE_PREPAID_POINT_REV_BIZ_FLG = dealOut2Key("HOUSEPREPAIDPOINTREVBIZFLG");

            /** ハウスプリペイド-ポイント利用業務フラグ. */
            public static final Key HOUSE_PREPAID_POINT_USE_BIZ_FLG = dealOut2Key("HOUSEPREPAIDPOINTUSEBIZFLG");

            /** ハウスプリペイド-ポイント利用取消業務フラグ. */
            public static final Key HOUSE_PREPAID_POINT_USE_REV_BIZ_FLG = dealOut2Key("HOUSEPREPAIDPOINTUSEREVBIZFLG");

            /** ハウスプリペイド-クーポンバリュー取扱フラグ. */
            public static final Key HOUSE_PREPAID_COUPON_VALUE_USE_FLG = dealOut2Key("HOUSEPREPAIDCOUPONVALUEUSEFLG");

            /** ハウスプリペイド-ポイントバリュー取扱フラグ. */
            public static final Key HOUSE_PREPAID_POINT_VALUE_USE_FLG = dealOut2Key("HOUSEPREPAIDPOINTVALUEUSEFLG");

            /** Ponta-決済GW IPアドレス. */
            public static final Key PONTA_IP_ADDRESS = dealOut2Key("PONTAIPADDRESS");

            /** Ponta-決済GW ポートNo.. */
            public static final Key PONTA_PORT_NO = dealOut2Key("PONTAPORTNO");

            /** Ponta-利用開始日. */
            public static final Key PONTA_USE_START_DAY = dealOut2Key("PONTAUSESTARTDAY");

            /** Ponta-利用停止日. */
            public static final Key PONTA_USE_END_DAY = dealOut2Key("PONTAUSEENDDAY");

            /** Ponta-ポイント照会業務フラグ. */
            public static final Key PONTA_POINT_INQUIRE_BIZ_FLG = dealOut2Key("PONTAPOINTINQUIREBIZFLG");

            /** Ponta-ポイント付与業務フラグ. */
            public static final Key PONTA_POINT_BIZ_FLG = dealOut2Key("PONTAPOINTBIZFLG");

            /** Ponta-ポイント利用業務フラグ. */
            public static final Key PONTA_USE_POINT_BIZ_FLG = dealOut2Key("PONTAUSEPOINTBIZFLG");

            /** Ponta-ポイント付与+利用業務フラグ. */
            public static final Key PONTA_POINT_USE_BIZ_FLG = dealOut2Key("PONTAPOINTUSEBIZFLG");

            /** Ponta-ポイント付与キャンセル業務フラグ. */
            public static final Key PONTA_POINT_CANCEL_BIZ_FLG = dealOut2Key("PONTAPOINTCANCELBIZFLG");

            /** Ponta-ポイント利用キャンセル業務フラグ. */
            public static final Key PONTA_USE_POINT_CANCEL_BIZ_FLG = dealOut2Key("PONTAUSEPOINTCANCELBIZFLG");

            /** Ponta-ポイント付与+利用キャンセル業務フラグ. */
            public static final Key PONTA_POINT_UC_BIZ_FLG = dealOut2Key("PONTAPOINTUCBIZFLG");

            /** 予備欄（設置）. */
            public static final Key OTHER2 = dealOut2Key("OTHER2");

            /** 予備欄（日次）. */
            public static final Key OTHER3 = dealOut2Key("OTHER3");

            // レジクーポン取得
            /** クーポン文言. */
            public static final Key COUPON_WORD = dealOut2Key("COUPONWORD");

            /** クーポン画像. */
            public static final Key COUPON_IMAGE = dealOut2Key("COUPONIMAGE");

            // phase3対応追加分

            /** NTPサーバーIPアドレス. */
            public static final Key NTP_IP_ADDRESS = dealOut2Key("NTPIPADDRESS");
            /** 楽天ポイント利用フラグ. */
            public static final Key RAKTEN_USE_FLG = dealOut2Key("RAKTENUSEFLG");
            /** dポイント利用フラグ. */
            public static final Key DPOINT_USE_FLG = dealOut2Key("DPOINTUSEFLG");
            /** 決済手段コード利用フラグ１. */
            public static final Key PAYMENT_MEANS_USE_FLAG1 = dealOut2Key("PAYMENTMEANSUSEFLAG1");
            /** 決済手段コード利用フラグ２. */
            public static final Key PAYMENT_MEANS_USE_FLAG2 = dealOut2Key("PAYMENTMEANSUSEFLAG2");
            /** 決済手段コード利用フラグ３. */
            public static final Key PAYMENT_MEANS_USE_FLAG3 = dealOut2Key("PAYMENTMEANSUSEFLAG3");
            /** 決済手段コード利用フラグ４. */
            public static final Key PAYMENT_MEANS_USE_FLAG4 = dealOut2Key("PAYMENTMEANSUSEFLAG4");
            /** 決済手段コード利用フラグ５. */
            public static final Key PAYMENT_MEANS_USE_FLAG5 = dealOut2Key("PAYMENTMEANSUSEFLAG5");
            /** 決済手段コード利用フラグ６. */
            public static final Key PAYMENT_MEANS_USE_FLAG6 = dealOut2Key("PAYMENTMEANSUSEFLAG6");
            /** 決済手段コード利用フラグ７. */
            public static final Key PAYMENT_MEANS_USE_FLAG7 = dealOut2Key("PAYMENTMEANSUSEFLAG7");
            /** 決済手段コード利用フラグ８. */
            public static final Key PAYMENT_MEANS_USE_FLAG8 = dealOut2Key("PAYMENTMEANSUSEFLAG8");
            /** 決済手段コード利用フラグ９. */
            public static final Key PAYMENT_MEANS_USE_FLAG9 = dealOut2Key("PAYMENTMEANSUSEFLAG9");
            /** 決済手段コード利用フラグ１０. */
            public static final Key PAYMENT_MEANS_USE_FLAG10 = dealOut2Key("PAYMENTMEANSUSEFLAG10");
            /** 決済手段コード利用フラグ１１. */
            public static final Key PAYMENT_MEANS_USE_FLAG11 = dealOut2Key("PAYMENTMEANSUSEFLAG11");
            /** 決済手段コード利用フラグ１２. */
            public static final Key PAYMENT_MEANS_USE_FLAG12 = dealOut2Key("PAYMENTMEANSUSEFLAG12");
            /** 決済手段コード利用フラグ１３. */
            public static final Key PAYMENT_MEANS_USE_FLAG13 = dealOut2Key("PAYMENTMEANSUSEFLAG13");
            /** 決済手段コード利用フラグ１４. */
            public static final Key PAYMENT_MEANS_USE_FLAG14 = dealOut2Key("PAYMENTMEANSUSEFLAG14");
            /** 決済手段コード利用フラグ１５. */
            public static final Key PAYMENT_MEANS_USE_FLAG15 = dealOut2Key("PAYMENTMEANSUSEFLAG15");
            /** 決済手段コード利用フラグ１６. */
            public static final Key PAYMENT_MEANS_USE_FLAG16 = dealOut2Key("PAYMENTMEANSUSEFLAG16");
            /** 決済手段コード利用フラグ１７. */
            public static final Key PAYMENT_MEANS_USE_FLAG17 = dealOut2Key("PAYMENTMEANSUSEFLAG17");
            /** 決済手段コード利用フラグ１８. */
            public static final Key PAYMENT_MEANS_USE_FLAG18 = dealOut2Key("PAYMENTMEANSUSEFLAG18");
            /** 決済手段コード利用フラグ１９. */
            public static final Key PAYMENT_MEANS_USE_FLAG19 = dealOut2Key("PAYMENTMEANSUSEFLAG19");
            /** 決済手段コード利用フラグ２０. */
            public static final Key PAYMENT_MEANS_USE_FLAG20 = dealOut2Key("PAYMENTMEANSUSEFLAG20");
            /** 端末分類. */
            public static final Key TERMINAL_CATEGORY = dealOut2Key("TERMINAL_CATEGORY");
            /** 加盟店業種コード. */
            public static final Key CREDIT_MBRSTORE_TYPE_CODE = dealOut2Key("CREDITMBRSTORETYPECODE");
            /** 加盟店会社コード. */
            public static final Key CREDIT_MBRSTORE_COMP_CODE = dealOut2Key("CREDITMBRSTORECOMPCODE");
            /** 店舗名（カナ）. */
            public static final Key STORE_NAME_KANA = dealOut2Key("STORENAMEKANA");
            /** 店舗名. */
            public static final Key STORE_NAME = dealOut2Key("STORENAME");
            /** 加盟店名称（カナ）. */
            public static final Key CREDIT_MEMBER_STORE_NAMEKANA = dealOut2Key("CREDITMEMBERSTORENAMEKANA");

            //TODO Redmine#153 Key名が重複
//            /** 加盟店名称. */
//            public static final Key CREDIT_MEMBER_STORE_NAME = dealOutKey("CREDITMEMBERSTORENAME");
//            /** 加盟店電話番号. */
//            public static final Key CREDIT_PHONE_NO = dealOutKey("CREDITPHONENO");
            /** レシートメッセージ種別. */
            public static final Key RECEIPT_PRINT_MESSAGE_TYPE = dealOut2Key("RECEIPTPRINTMESSAGETYPE");
            /** レシート出力種別. */
            public static final Key CREDIT_RECEIPT_PRINT_WAY = dealOut2Key("CREDITRECEIPTPRINTWAY");

            //TODO Redmine#153 Key名が重複
//            /** 加盟店名（大文字英字）. */
//            public static final Key CREDIT_MEMBER_STORE_NAME = dealOutKey("CREDITMEMBERSTORENAME");
//            /** 所在地（大文字英字）. */
//            public static final Key CREDIT_PHONE_NO = dealOutKey("CREDITPHONENO");


            /** レシート出力種別. */
            public static final Key GINREN_RECEIPT_PRINT_WAY = dealOut2Key("GINRENRECEIPTPRINTWAY");
            /** クレジットKID件数. */
            public static final Key CREDIT_KID_COUNT = dealOut2Key("CREDITKIDCOUNT");
            /** KID ※キー名は連番を振って使用する. */
            public static final Key CREDIT_KID_PREFIX = dealOut2Key("CREDITKID");
            /** 被仕向会社コード ※キー名は連番を振って使用する. */
            public static final Key CREDIT_INDCCOMP_CODE_PREFIX = dealOut2Key("CREDITINDCCOMPCODE");
            /** レシート印字用カード会社名 ※キー名は連番を振って使用する. */
            public static final Key CREDIT_RECEIPT_COMPANY_NAME_PREFIX = dealOut2Key("CREDITRECEIPTCOMPANYNAME");
            /** 売上件数 ※キー名は連番を振って使用する.*/
            public static final Key CREDIT_SALES_COUNT_PREFIX = dealOut2Key("CREDITSALESCOUNT");
            /** 売上金額 ※キー名は連番を振って使用する. */
            public static final Key CREDIT_SALES_AMOUNT_PREFIX = dealOut2Key("CREDITSALESAMOUNT");
            /** 取消件数 ※キー名は連番を振って使用する. */
            public static final Key CREDIT_CANCEL_COUNT_PREFIX = dealOut2Key("CREDITCANCELCOUNT");
            /** 取消金額 ※キー名は連番を振って使用する. */
            public static final Key CREDIT_CANCEL_AMOUNT_PREFIX = dealOut2Key("CREDITCANCELAMOUNT");
            /** 返品件数 ※キー名は連番を振って使用する. */
            public static final Key CREDIT_RETURN_COUNT_PREFIX = dealOut2Key("CREDITRETURNCOUNT");
            /** 返品金額 ※キー名は連番を振って使用する. */
            public static final Key CREDIT_RETURN_AMOUNT_PREFIX = dealOut2Key("CREDITRETURNAMOUNT");
            /** 承認後売上件数 ※キー名は連番を振って使用する. */
            public static final Key CREDIT_VOICE_SALES_COUNT_PREFIX = dealOut2Key("CREDITVOICESALESCOUNT");
            /** 承認後売上金額 ※キー名は連番を振って使用する. */
            public static final Key CREDIT_VOICE_SALES_AMOUNT_PREFIX = dealOut2Key("CREDITVOICESALESAMOUNT");
            /** トータル売上件数. */
            public static final Key CREDIT_TOTAL_SALES_COUNT = dealOut2Key("CREDITTOTALSALESCOUNT");
            /** トータル売上金額. */
            public static final Key CREDIT_TOTAL_SALES_AMOUNT = dealOut2Key("CREDITTOTALSALESAMOUNT");
            /** トータル取消件数. */
            public static final Key CREDIT_TOTAL_CANCEL_COUNT = dealOut2Key("CREDITTOTALCANCELCOUNT");
            /** トータル取消金額. */
            public static final Key CREDIT_TOTAL_CANCEL_AMOUNT = dealOut2Key("CREDITTOTALCANCELAMOUNT");
            /** トータル返品件数. */
            public static final Key CREDIT_TOTAL_RETURN_COUNT = dealOut2Key("CREDITTOTALRETURNCOUNT");
            /** トータル返品金額. */
            public static final Key CREDIT_TOTAL_RETURN_AMOUNT = dealOut2Key("CREDITTOTALRETURNAMOUNT");
            /** トータル承認後売上件数. */
            public static final Key CREDIT_TOTAL_VOICE_SALES_COUNT = dealOut2Key("CREDITTOTALVOICESALESCOUNT");
            /** トータル承認後売上金額. */
            public static final Key CREDIT_TOTAL_VOICE_SALES_AMOUNT = dealOut2Key("CREDITTOTALVOICESALESAMOUNT");
            /** 銀聯KID件数. */
            public static final Key GINREN_KID_COUNT = dealOut2Key("GINRENKIDCOUNT");
            /** KID ※キー名は連番を振って使用する. */
            public static final Key GINREN_KID_PREFIX = dealOut2Key("GINRENKID");
            /** 被仕向会社コード ※キー名は連番を振って使用する. */
            public static final Key GINREN_INDCCOMP_CODE_PREFIX = dealOut2Key("GINRENINDCCOMPCODE");
            /** レシート印字用カード会社名 ※キー名は連番を振って使用する. */
            public static final Key GINREN_RECEIPT_COMPANY_NAME_PREFIX = dealOut2Key("GINRENRECEIPTCOMPANYNAME");
            /** 売上件数 ※キー名は連番を振って使用する. */
            public static final Key GINREN_SALES_COUNT_PREFIX = dealOut2Key("GINRENSALESCOUNT");
            /** 売上金額 ※キー名は連番を振って使用する. */
            public static final Key GINREN_SALES_AMOUNT_PREFIX = dealOut2Key("GINRENSALESAMOUNT");
            /** 取消件数 ※キー名は連番を振って使用する. */
            public static final Key GINREN_CANCEL_COUNT_PREFIX = dealOut2Key("GINRENCANCELCOUNT");
            /** 取消金額 ※キー名は連番を振って使用する. */
            public static final Key GINREN_CANCEL_AMOUNT_PREFIX = dealOut2Key("GINRENCANCELAMOUNT");
            /** トータル売上件数. */
            public static final Key GINREN_TOTAL_SALES_COUNT = dealOut2Key("GINRENTOTALSALESCOUNT");
            /** トータル売上金額. */
            public static final Key GINREN_TOTAL_SALES_AMOUNT = dealOut2Key("GINRENTOTALSALESAMOUNT");
            /** トータル取消件数. */
            public static final Key GINREN_TOTAL_CANCEL_COUNT = dealOut2Key("GINRENTOTALCANCELCOUNT");
            /** トータル取消金額. */
            public static final Key GINREN_TOTAL_CANCEL_AMOUNT = dealOut2Key("GINRENTOTALCANCELAMOUNT");

            // phase3対応追加分 - ポイント
            /** Pontaレシート出力種別. */
            public static final Key PONTA_RECEIPT_PRINTWAY = dealOut2Key("PONTARECEIPTPRINTWAY");
            /** Pontaポイントレート. */
            public static final Key PONTA_POINT_RATE = dealOut2Key("PONTAPOINTRATE");
            /** Pontaポイント利用単位. */
            public static final Key PONTA_POINT_USE_UNIT = dealOut2Key("PONTAPOINTUSEUNIT");
            /** Ponta金額上限. */
            public static final Key PONTA_LIMIT_AMOUNT = dealOut2Key("PONTALIMITAMOUNT");
            /** Ponta消費税率. */
            public static final Key PONTA_TAX_RATE = dealOut2Key("PONTATAXRATE");
            /** Ponta税端数処理. */
            public static final Key PONTA_TAX_ROUND = dealOut2Key("PONTATAXROUND");
            /** Pontaキャンペーン倍率. */
            public static final Key PONTA_CAMPAIGN_MULTIPLE1 = dealOut2Key("PONTACAMPAIGNMULTIPLE1");
            /** Pontaキャンペーン倍率種別. */
            public static final Key PONTA_CAMPAIGN_RATE_TYPE = dealOut2Key("PONTACAMPAIGNRATETYPE");
            /** Pontaキャンペーン取扱フラグ. */
            public static final Key PONTA_CAMPAIGN_FLG = dealOut2Key("PONTACAMPAIGNFLG");
            /** Pontaキャンペーン倍率適用開始日. */
            public static final Key PONTA_CAMPAIGN_PERIOD_FROM1 = dealOut2Key("PONTACAMPAIGNPERIODFROM1");
            /** Pontaキャンペーン倍率適用終了日. */
            public static final Key PONTA_CAMPAIGN_PERIODTO1 = dealOut2Key("PONTACAMPAIGNPERIODTO1");
            /** Ponta税率(新）. */
            public static final Key PONTA_TAX_NEW = dealOut2Key("PONTATAXNEW");
            /** Ponta税率(新）適用開始日. */
            public static final Key PONTA_TAX_NEW_DAY = dealOut2Key("PONTATAXNEWDAY");
            /** dポイントGW IPアドレス. */
            public static final Key DPOINT_IP_ADDRESS = dealOut2Key("DPOINTIPADDRESS");
            /** dポイントGW ポートNo.. */
            public static final Key DPOINT_PORT_NO = dealOut2Key("DPOINTPORTNO");
            /** dポイント利用開始日. */
            public static final Key DPOINT_USE_STARTDAY = dealOut2Key("DPOINTUSESTARTDAY");
            /** dポイント利用停止日. */
            public static final Key DPOINT_USE_ENDDAY = dealOut2Key("DPOINTUSEENDDAY");
            /** dポイントレシート出力種別. */
            public static final Key DPOINT_RECEIPT_PRINT_WAY = dealOut2Key("DPOINRECEIPTPRINTWAY");
            /** 残高照会業務フラグ. */
            public static final Key DPOINT_POINT_INQUIRE_BIZFLG = dealOut2Key("DPOINTPOINTINQUIREBIZFLG");
            /** 加算業務フラグ. */
            public static final Key DPOINT_POINT_BIZFLG = dealOut2Key("DPOINTPOINTBIZFLG");
            /** 利用業務フラグ. */
            public static final Key DPOINT_USE_POINT_BIZFLG = dealOut2Key("DPOINTUSEPOINTBIZFLG");
            /** 加算取消業務フラグ. */
            public static final Key DPOINT_POINT_CANCEL_BIZFLG = dealOut2Key("DPOINTPOINTCANCELBIZFLG");
            /** 利用取消業務フラグ. */
            public static final Key DPOINT_USE_POINT_CANCEL_BIZFLG = dealOut2Key("DPOINTUSEPOINTCANCELBIZFLG");
            /** dポイントポイントレート. */
            public static final Key DPOINT_POINT_RATE = dealOut2Key("DPOINTPOINTRATE");
            /** dポイントポイント利用単位. */
            public static final Key DPOINT_POINT_USE_UNIT = dealOut2Key("DPOINTPOINTUSEUNIT");
            /** dポイント金額上限. */
            public static final Key DPOINT_LIMIT_AMOUNT = dealOut2Key("DPOINTLIMITAMOUNT");
            /** dポイント消費税率. */
            public static final Key DPOINT_TAX_RATE = dealOut2Key("DPOINTTAXRATE");
            /** dポイント税端数処理. */
            public static final Key DPOINT_TAX_ROUND = dealOut2Key("DPOINTTAXROUND");
            /** dポイントキャンペーン倍率. */
            public static final Key DPOINT_CAMPAIGN_MULTIPLE1 = dealOut2Key("DPOINTCAMPAIGNMULTIPLE1");
            /** dポイントキャンペーン倍率種別. */
            public static final Key DPOINT_CAMPAIGN_RATE_TYPE = dealOut2Key("DPOINTCAMPAIGNRATETYPE");
            /** dポイントキャンペーン取扱フラグ. */
            public static final Key DPOINT_CAMPAIGN_FLG = dealOut2Key("DPOINTCAMPAIGNFLG");
            /** dポイントキャンペーン倍率適用開始日. */
            public static final Key DPOINT_CAMPAIGN_PERIOD_FROM1 = dealOut2Key("DPOINTCAMPAIGNPERIODFROM1");
            /** dポイントキャンペーン倍率適用終了日. */
            public static final Key DPOINT_CAMPAIGN_PERIOD_TO1 = dealOut2Key("DPOINTCAMPAIGNPERIODTO1");
            /** dポイント税率(新）. */
            public static final Key DPOINT_TAX_NEW = dealOut2Key("DPOINTTAXNEW");
            /** dポイント税率(新）適用開始日. */
            public static final Key DPOINT_TAX_NEW_DAY = dealOut2Key("DPOINTTAXNEWDAY");
            /** 返品件数. */
            public static final Key CREDITRETURNCOUNT1 = dealOut2Key("CREDIT_RETURN_COUNT1");
            /** 返品金額. */
            public static final Key CREDITRETURNAMOUNT1 = dealOut2Key("CREDIT_RETURN_AMOUNT1");
            /** 承認後売上件数. */
            public static final Key CREDITVOICESALESCOUNT1 = dealOut2Key("CREDIT_VOICE_SALES_COUNT1");
            /** 承認後売上金額. */
            public static final Key CREDITVOICESALESAMOUNT1 = dealOut2Key("CREDIT_VOICE_SALES_AMOUNT1");
            /** トータル売上件数. */
            public static final Key CREDITTOTALSALESCOUNT = dealOut2Key("CREDIT_TOTAL_SALES_COUNT");
            /** トータル売上金額. */
            public static final Key CREDITTOTALSALESAMOUNT = dealOut2Key("CREDIT_TOTAL_SALES_AMOUNT");
            /** トータル取消件数. */
            public static final Key CREDITTOTALCANCELCOUNT = dealOut2Key("CREDIT_TOTAL_CANCEL_COUNT");
            /** トータル取消金額. */
            public static final Key CREDITTOTALCANCELAMOUNT = dealOut2Key("CREDIT_TOTAL_CANCEL_AMOUNT");
            /** トータル返品件数. */
            public static final Key CREDITTOTALRETURNCOUNT = dealOut2Key("CREDIT_TOTAL_RETURN_COUNT");
            /** トータル返品金額. */
            public static final Key CREDITTOTALRETURNAMOUNT = dealOut2Key("CREDIT_TOTAL_RETURN_AMOUNT");
            /** トータル承認後売上件数. */
            public static final Key CREDITTOTALVOICESALESCOUNT = dealOut2Key("CREDIT_TOTAL_VOICE_SALES_COUNT");
            /** トータル承認後売上金額. */
            public static final Key CREDITTOTALVOICESALESAMOUNT = dealOut2Key("CREDIT_TOTAL_VOICE_SALES_AMOUNT");
            /** 銀聯KID件数. */
            public static final Key GINRENKIDCOUNT = dealOut2Key("GINREN_KID_COUNT");
            /** KID. */
            public static final Key GINRENKID1 = dealOut2Key("GINREN_KID1");
            /** 被仕向会社コード. */
            public static final Key GINRENINDCCOMPCODE1 = dealOut2Key("GINREN_INDC_COMPCODE1");
            /** レシート印字用カード会社名. */
            public static final Key GINRENRECEIPTCOMPANYNAME1 = dealOut2Key("GINREN_RECEIPT_COMPANY_NAME1");
            /** 売上件数. */
            public static final Key GINRENSALESCOUNT1 = dealOut2Key("GINREN_SALES_COUNT1");
            /** 売上金額. */
            public static final Key GINRENSALESAMOUNT1 = dealOut2Key("GINREN_SALES_AMOUNT1");
            /** 取消件数. */
            public static final Key GINRENCANCELCOUNT1 = dealOut2Key("GINREN_CANCEL_COUNT1");
            /** 取消金額. */
            public static final Key GINRENCANCELAMOUNT1 = dealOut2Key("GINREN_CANCEL_AMOUNT1");
            /** トータル売上件数. */
            public static final Key GINRENTOTALSALESCOUNT = dealOut2Key("GINREN_TOTAL_SALES_COUNT");
            /** トータル売上金額. */
            public static final Key GINRENTOTALSALESAMOUNT = dealOut2Key("GINREN_TOTAL_SALES_AMOUNT");
            /** トータル取消件数. */
            public static final Key GINRENTOTALCANCELCOUNT = dealOut2Key("GINREN_TOTAL_CANCEL_COUNT");
            /** トータル取消金額. */
            public static final Key GINRENTOTALCANCELAMOUNT = dealOut2Key("GINREN_TOTAL_CANCEL_AMOUNT");


            /**
             * <p>
             * privateコンストラクタ。
             * </p>
             *
             * @author d317450
             *
             * @param text キー名
             */
            private DealOut2(final String text) {
                super(text);
            }

            /**
             * <p>
             * 決済共通レスポンスからすべてのレスポンスをMapで取得する。
             * </p>
             *
             * @author d317450
             *
             * @param paymentResponse 決済共通レスポンス
             * @return レスポンスマップ
             */
            public static Map<PaymentResponse.Key, String> entry(PaymentResponse paymentResponse) {
                return entry(DEAL_OUT_KEY_MAP, paymentResponse);
            }

            /**
             * <p>
             * Keyを生成する。
             * </p>
             *
             * @author d317450
             *
             * @param text キー名
             * @return Keyインスタンス
             */
            private static DealOut dealOut2Key(String text) {
                // Key生成
                DealOut key = new DealOut(text);
                // Mapに追加する
                DEAL_OUT_KEY_MAP.put(key.name(), key);

                return key;
            }


        }

        /**
         * <p>
         * privateコンストラクタ。
         * </p>
         *
         * @author d317450
         *
         */
        private Keys() {
            // Nothing to do...
        }
    }

    /**
     * <p>キーが既に含まれるか。</p>
     *
     * @param key キー
     * @return true:キーが含まれる／false:キーが含まれない
     */
    public boolean containsKey(PaymentResponse.Key key) {
        if (key == null) {
            return false;
        }
        return this.param.containsKey(key.name());
    }
    /**
     * <p>
     * レスポンスパラメータの値を取得します。
     * </p>
     *
     * @author d317450
     *
     * @param key キー
     * @return キーに対応する値
     */
    public String getValue(PaymentResponse.Key key) {
        if (key == null) {
            return null;
        }
        return this.param.get(key.name());
    }

    /**
     * <p>
     * レスポンスパラメータの値を設定します。
     * </p>
     *
     * @author d317450
     *
     * @param key キー
     * @param value キーに対応する値
     */
    public void putValue(PaymentResponse.Key key, String value) {
        if (key != null) {
            this.param.put(key.name(), value);
        }
    }

    /**
     * <p>
     * レスポンスパラメータのバイナリ値を取得します。
     * </p>
     *
     * @author d317450
     *
     * @param key キー
     * @return キーに対応するバイナリデータ
     * @throws PaymentException バイナリ変換失敗
     */
    public byte[] getBinaryValue(PaymentResponse.Key key) throws PaymentException {
        String hexText = getValue(key);
        if (hexText == null) {
            return null;
        }

        try {
            // HEX文字列→バイナリ変換
            return Hex.decodeHex(hexText.toCharArray());
        } catch (DecoderException e) {
            throw new PaymentException(e);
        }
    }

    /**
     * <p>
     * レスポンスパラメータのバイナリ値を設定します。
     * </p>
     *
     * @author d317450
     *
     * @param key キー
     * @param value キーに対応するバイナリデータ
     */
    public void putBinaryValue(PaymentResponse.Key key, byte[] value) {
        if (value != null) {
            // バイナリ→HEX文字列変換
            putValue(key, Hex.encodeHexString(value));
        }
    }

    /**
     * <p>
     * レスポンスパラメータの値を設定します。
     * 動的レスポンスでキーの末尾に連番が必要な場合など
     * </p>
     *
     * @author d317450
     *
     * @param key キー
     * @param value キーに対応する値
     * @param number キーの末尾につく連番
     */
    public void putValue(PaymentResponse.Key key, int number, String value) {
        if (key != null) {
            this.param.put(key.name() + number, value);
        }
    }


    /**
     * <p>
     * キーが既に含まれるか。
     * 動的レスポンスでキーの末尾に連番が必要な場合など
     * </p>
     *
     * @param key キー
     * @return true:キーが含まれる／false:キーが含まれない
     * @param number キーの末尾につく連番
     */
    public boolean containsKey(PaymentResponse.Key key, int number) {
        if (key == null) {
            return false;
        }
        return this.param.containsKey(key.name() + number);
    }
    /**
     * <p>
     * レスポンスパラメータの値を取得します。
     * 動的レスポンスでキーの末尾に連番が必要な場合など
     * </p>
     *
     *
     * @param key キー
     * @param number キーの末尾につく連番
     * @return キーに対応する値
     */
    public String getValue(PaymentResponse.Key key, int number) {
        if (key == null) {
            return null;
        }
        return this.param.get(key.name() + number);
    }

    /**
     * <p>決済共通レスポンスに含まれるキーセットを返却する。</p>
     *
     * @return キーセット
     */
    public Set<String> keySet() {
        return this.param.keySet();
    }

    /**
     * <p>決済共通レスポンスの値を取得する。</p>
     *
     * @param key キー
     * @return キーに対する値
     */
    public String getValue(String key) {
        return this.param.get(key);
    }


}

package jp.co.dnp.pssgw.payment.gw.service.paylogic.dealout2.impl;

import java.util.HashMap;
import java.util.Map;

import jp.co.dnp.pssgw.payment.core.db.session.DatabaseSession;
import jp.co.dnp.pssgw.payment.core.setting.ApplicationConfig;
import jp.co.dnp.pssgw.payment.core.setting.ApplicationProperty;
import jp.co.dnp.pssgw.payment.core.util.DateUtility;
import jp.co.dnp.pssgw.payment.gw.PaymentException;
import jp.co.dnp.pssgw.payment.gw.PaymentRequest;
import jp.co.dnp.pssgw.payment.gw.PaymentResponse;
import jp.co.dnp.pssgw.payment.gw.constants.PaymentConst;
import jp.co.dnp.pssgw.payment.gw.constants.enums.CouponOutputType;

/**<p>
 * 設定情報取得 - 共通.
 * </p>
 *
 * @author cC22273
 */
public final class PaymentLogicGetCommonConfigurationImpl extends PaymentLogicConfiguration {

    /** NTP接続先IPアドレス。 */
    public static final  String NTP_IP_ADDRESS = "ntpIpAddress";

    /**<p>コンストラクタ。</p>
     *
     * @param databaseSession データベースセッション
     */
    public PaymentLogicGetCommonConfigurationImpl(DatabaseSession databaseSession) {
        super(databaseSession);
    }

    /**<p>
     * 決済共通レスポンス生成。
     * </p>
     */
    @Override
    public PaymentResponse creatPaymentResponse(PaymentRequest paymentRequest,
        PaymentResponse paymentResponse) throws PaymentException {
        // 疎通確認（設置）の決済共通レスポンスを生成する。

        // 端末送信日時取得
        String tradeDate = paymentRequest.getValue(PaymentRequest.Keys.DealOut.TRADEDATE);

        // 設定ファイルの取得
        Map<String, String> property = getApplicationPropreties();

        // 決済共通レスポンスの端末機能共通の値をセット
        initPaymentResponse(paymentRequest, paymentResponse);

        /** 端末利用開始日. */
        paymentResponse.putValue(PaymentResponse.Keys.DealOut.USE_START_DAY,
            DateUtility.formatYYYYMMDD(getTerminalEntity().getUseStartDay()));
        /** 端末利用停止日. */
        paymentResponse.putValue(PaymentResponse.Keys.DealOut.USE_END_DAY,
            DateUtility.formatYYYYMMDD(getTerminalEntity().getUseEndDay()));
        /** NTPサーバーIPアドレス. */
        paymentResponse.putValue(PaymentResponse.Keys.DealOut.NTP_IP_ADDRESS,
            ipAddressSplit(property.get(NTP_IP_ADDRESS)));
        /** クレジット利用フラグ. */
        paymentResponse.putValue(PaymentResponse.Keys.DealOut.CREDIT_USE_FLG,
            reverseFlagProc(isCreditTerminalUseFlg(tradeDate)));
        /** 銀聯利用フラグ. */
        paymentResponse.putValue(PaymentResponse.Keys.DealOut.GINREN_USE_FLG,
            reverseFlagProc(isGinrenTerminalUseFlg(tradeDate)));
        /** ハウスポイント利用フラグ. */
        paymentResponse.putValue(PaymentResponse.Keys.DealOut.HOUSE_POINT_USE_FLG,
            reverseFlagProc(isHousePointTerminalUseFlg(tradeDate)));
        /** ハウスプリペイド利用フラグ. */
        paymentResponse.putValue(PaymentResponse.Keys.DealOut.HOUSE_PREPAID_USE_FLG,
            reverseFlagProc(isHousePrepaidTerminalUseFlg(tradeDate)));
        /** Ponta利用フラグ. */
        paymentResponse.putValue(PaymentResponse.Keys.DealOut.PONTA_USE_FLG,
            reverseFlagProc(isPontaTerminalUseFlg(tradeDate)));
        /** 楽天ポイント利用フラグ. */
        paymentResponse.putValue(PaymentResponse.Keys.DealOut.RAKTEN_USE_FLG,
            reverseFlagProc(isRakutenPointTerminalUseFlg(tradeDate)));
        /** dポイント利用フラグ. */
        paymentResponse.putValue(PaymentResponse.Keys.DealOut.DPOINT_USE_FLG,
            reverseFlagProc(isDpointTerminalUseFlg(tradeDate)));
        /** クーポン利用フラグ. */
        paymentResponse.putValue(PaymentResponse.Keys.DealOut.COUPON_USE_FLG,
            convertCouponOutputTypeUid(getTerminalEntity().getStoreEntity()
                .getDepartmentEntity().getClientCompanyEntity().getCouponOutputTypeUid()));
        /** 端末形態. */
        paymentResponse.putValue(PaymentResponse.Keys.DealOut.TERMINAL_MOBILE,
            String.valueOf(getTerminalEntity().getTerminalCategoryEntity().getTerminalTypeUid()));
        /** 端末分類. */
        paymentResponse.putValue(PaymentResponse.Keys.DealOut.TERMINAL_CATEGORY,
            String.valueOf(getTerminalEntity().getTerminalCategoryEntity().getTerminalCategoryId()));
        /** 決済連動利用フラグ. */
        paymentResponse.putValue(PaymentResponse.Keys.DealOut.PAYMENT_LINK_USE_FLG,
            reverseFlagProc(getTerminalEntity().getStoreEntity().getDepartmentEntity()
                .getClientCompanyEntity().isPaymentLinkUseFlg()));
        /** 加盟店業種コード. */
        paymentResponse.putValue(PaymentResponse.Keys.DealOut.CREDIT_MBR_STORE_TYPE_CODE,
            getTerminalEntity().getStoreEntity().getMemberStoreCategoryCd());
        /** 加盟店会社コード. */
        paymentResponse.putValue(PaymentResponse.Keys.DealOut.CREDIT_MBR_STORE_COMP_CODE,
            getTerminalEntity().getStoreEntity().getMemberStoreCompanyCd());
        /** 店舗名（カナ）. */
        paymentResponse.putValue(PaymentResponse.Keys.DealOut.STORE_NAME_KANA,
            getTerminalEntity().getStoreEntity().getStoreNameKana());
        /** 店舗名. */
        paymentResponse.putValue(PaymentResponse.Keys.DealOut.STORE_NAME,
            getTerminalEntity().getStoreEntity().getStoreName());
        /** 加盟店名称（カナ）. */
        paymentResponse.putValue(PaymentResponse.Keys.DealOut.CREDIT_MEMBER_STORE_NAMEKANA,
            getTerminalEntity().getStoreEntity().getMemberStoreNameKana());
        //TODO Redmine#153 Key名が重複
        /** 加盟店名称. */
        paymentResponse.putValue(PaymentResponse.Keys.DealOut.CREDIT_MEMBER_STORE_NAME,
            getTerminalEntity().getStoreEntity().getStoreName());
        //TODO Redmine#153 Key名が重複
        /** 加盟店電話番号. */
        paymentResponse.putValue(PaymentResponse.Keys.DealOut.CREDIT_PHONE_NO,
            getTerminalEntity().getStoreEntity().getPhoneNo());
        /** レシートメッセージ種別. */
        if (getTerminalEntity().getReceiptMessageTypeUid() != null) {
            paymentResponse.putValue(PaymentResponse.Keys.DealOut.RECEIPT_PRINT_MESSAGE_TYPE,
                getTerminalEntity().getReceiptMessageTypeUid().toString());
        }

        return paymentResponse;
    }

    /**<p>設定ファイルの値を取得する。</p>
     * @return propertyMap
    */
    @Override
    protected Map<String, String> getApplicationPropreties() {
        // application.propertiesを取得
        ApplicationProperty applicationProperty = ApplicationConfig.getApplicationProperty();

        Map<String, String> propertyMap = new HashMap<String, String>();

        // NTP接続先IPアドレス
        propertyMap.put(NTP_IP_ADDRESS, applicationProperty.getStringValue(
            ApplicationProperty.PSSGW_CORE_NTP_IP_ADDRESS));

        return propertyMap;
    }

    /**<p>
     * クーポン出力方法UIDを変換する。
     * 0→1
     * 1or2→0
     * </p>
     *
     * @param couponOutputTypeUid クーポン出力方法UID
     * @return クーポン利用フラグ
     */
    private String convertCouponOutputTypeUid(Integer couponOutputTypeUid) {

        String couponUseflg = null;
        // レシート出力なし(0)の場合
        if (CouponOutputType.RECEIPT_NONE.getUid() == couponOutputTypeUid) {
            // 未使用(1)
            couponUseflg  = PaymentConst.Common.FLG_ON;
        } else { // レシート一括出力(1)かレシート分割出力(2)の場合
            // 使用(0)
            couponUseflg = PaymentConst.Common.FLG_OFF;
        }
        return couponUseflg;
    }

}
package jp.co.dnp.pssgw.payment.gw.service.paylogic.dealout2.impl;

import java.util.Date;
import java.util.HashMap;
import java.util.List;
import java.util.Map;

import org.hibernate.HibernateException;
import org.hibernate.ObjectNotFoundException;

import jp.co.dnp.pssgw.payment.core.db.dao.common.TerminalDao;
import jp.co.dnp.pssgw.payment.core.db.entity.common.ClientCompanyEntity;
import jp.co.dnp.pssgw.payment.core.db.entity.common.CreditTerminalEntity;
import jp.co.dnp.pssgw.payment.core.db.entity.common.DepartmentEntity;
import jp.co.dnp.pssgw.payment.core.db.entity.common.DpointTerminalEntity;
import jp.co.dnp.pssgw.payment.core.db.entity.common.GinrenTerminalEntity;
import jp.co.dnp.pssgw.payment.core.db.entity.common.HousePointTerminalEntity;
import jp.co.dnp.pssgw.payment.core.db.entity.common.HousePrepaidTerminalEntity;
import jp.co.dnp.pssgw.payment.core.db.entity.common.PontaTerminalEntity;
import jp.co.dnp.pssgw.payment.core.db.entity.common.RkPointTerminalEntity;
import jp.co.dnp.pssgw.payment.core.db.entity.common.StoreEntity;
import jp.co.dnp.pssgw.payment.core.db.entity.common.TerminalCategoryEntity;
import jp.co.dnp.pssgw.payment.core.db.entity.common.TerminalEntity;
import jp.co.dnp.pssgw.payment.core.db.session.DatabaseSession;
import jp.co.dnp.pssgw.payment.core.util.DateUtility;
import jp.co.dnp.pssgw.payment.gw.PaymentException;
import jp.co.dnp.pssgw.payment.gw.PaymentRequest;
import jp.co.dnp.pssgw.payment.gw.PaymentResponse;
import jp.co.dnp.pssgw.payment.gw.constants.PaymentConst;
import jp.co.dnp.pssgw.payment.gw.constants.PaymentErrorCode;
import jp.co.dnp.pssgw.payment.gw.constants.enums.PaymentWay;
import jp.co.dnp.pssgw.payment.gw.constants.enums.RemovedUid;
import jp.co.dnp.pssgw.payment.gw.service.paylogic.dealout2.PaymentLogicTerminalFunction;

/**
 * <p>
 * 設定情報取得の共通処理。
 * </p>
 *
 * @author cC19360
 */
public abstract class PaymentLogicConfiguration extends
    PaymentLogicTerminalFunction {

    /** エラーコードマップ。 */
    private HashMap<ErrorCodeMapKey, String> errorCodeMap = new HashMap<ErrorCodeMapKey, String>();

    /** エラーコードマップのキー。 */
    protected enum ErrorCodeMapKey {
        /** データベース関連のエラーが発生した場合. */
        ERR_DB_ERROR;
    }

    /** 端末エンティティ。 */
    private TerminalEntity terminalEntity = null;
    /** 端末分類エンティティ。 */
    private TerminalCategoryEntity terminalCategoryEntity = null;
    /** 契約企業エンティティ。 */
    private ClientCompanyEntity clientCompanyEntity = null;
    /** 店舗エンティティ。 */
    private StoreEntity storeEntity = null;
    /** 所属エンティティ。 */
    private DepartmentEntity departmentEntity = null;
    /** クレジット端末. */
    private CreditTerminalEntity creditTerminalEntity = null;
    /** 銀聯端末. */
    private GinrenTerminalEntity ginrenTerminalEntity = null;
    /** ハウスプリペイド端末. */
    private HousePrepaidTerminalEntity housePrepaidTerminalEntity = null;
    /** ハウスポイント端末. */
    private HousePointTerminalEntity housePointTerminalEntity = null;
    /** Ponta端末. */
    private PontaTerminalEntity pontaTerminalEntity = null;
    /** 楽天ポイント端末. */
    private RkPointTerminalEntity rkPointTerminalEntity = null;
    /** dポイント端末. */
    private DpointTerminalEntity dPointTerminalEntity = null;
    /** 決済手段. */
    private List<Integer> paymentWay = null;


    /**<p>コンストラクタ。</p>
     *
     * @param databaseSession データベースセッション
     */
    public PaymentLogicConfiguration(DatabaseSession databaseSession) {
        super(databaseSession);
        // 設定情報取得のエラーコードを定義
        getErrorCodeMap().put(ErrorCodeMapKey.ERR_DB_ERROR,
            PaymentErrorCode.DealOut.ERR_CONFIGURATION_DB_ERROR);
    }

    /**
     * 設定情報取得の共通ロジック。
     */
    @Override
    protected PaymentResponse executeLogic(PaymentRequest paymentRequest, PaymentResponse paymentResponse)
        throws PaymentException {

        try {

            // 決済レスポンスの生成
            creatPaymentResponse(paymentRequest,  paymentResponse);

            return paymentResponse;

        } catch (PaymentException e) {
            throw e;
        } catch (HibernateException e) {
            throw new PaymentException(errorCodeMap.get(ErrorCodeMapKey.ERR_DB_ERROR), e);
        }

    }

    /**
     * <p>
     * 端末識別番号(TID)を条件に端末データ、および決済手段UIDを問い合わせる。
     * </p>
     *
     * @param value 端末識別番号(TID)
     * @throws PaymentException 端末の取得に失敗した場合
     */
    @Override
    protected void findTerminalByTerminalId(String terminalId) throws PaymentException {

        TerminalDao dao = new TerminalDao(getCommonSession());
        Object[] result = dao.findTerminalByTerminalIdGetConfiguration(terminalId);
        paymentWay = dao.findPaymentWayUidByTerminalId(terminalId);

        if (result == null) {
            throw new PaymentException(errorCodeMap.get(ErrorCodeMapKey.ERR_DB_ERROR));
        } else if (paymentWay == null) {
            throw new PaymentException(errorCodeMap.get(ErrorCodeMapKey.ERR_DB_ERROR));
        }

        terminalEntity             = (TerminalEntity)             result[0];
        clientCompanyEntity        = (ClientCompanyEntity)        result[1];
        creditTerminalEntity       = (CreditTerminalEntity)       result[2];
        ginrenTerminalEntity       = (GinrenTerminalEntity)       result[3];
        housePrepaidTerminalEntity = (HousePrepaidTerminalEntity) result[4];
        housePointTerminalEntity   = (HousePointTerminalEntity)   result[5];
        pontaTerminalEntity        = (PontaTerminalEntity)        result[6];
        terminalCategoryEntity     = (TerminalCategoryEntity)     result[7];
        storeEntity                = (StoreEntity)                result[8];
        departmentEntity           = (DepartmentEntity)           result[9];
        rkPointTerminalEntity = (RkPointTerminalEntity)           result[10];
        dPointTerminalEntity = (DpointTerminalEntity)           result[11];

    }

    /**<p>設定ファイルの値を取得する。</p>
     * @return propertyMap
    */
    protected abstract Map<String, String> getApplicationPropreties();

    /**<p>決済共通レスポンスを生成する。</p>
     *
     * @param paymentRequest 決済共通リクエスト
     * @param paymentResponse 決済共通レスポンス
     * @return 決済共通レスポンス
     * @throws PaymentException 決済サービスエラー
     */
    public abstract PaymentResponse creatPaymentResponse(PaymentRequest paymentRequest,
        PaymentResponse paymentResponse) throws PaymentException;

    /**
     * 決済共通リクエストパラメータの入力チェックを行う。
     */
    @Override
    protected void validateParam(PaymentRequest paymentRequest) throws PaymentException {
        // 設定情報取得では未使用
    }

    /**<p>クレジット利用フラグを判定する。</p>
    *
    * @param baseTime 現在時刻
    * @return true：使用  false：未使用
    */
    protected boolean isCreditTerminalUseFlg(String baseTime) {

        boolean creditUseFlg = false;

        // クレジット利用フラグ
        try {
            if (getTerminalEntity().getCreditTerminalEntity() != null
                && getPaymentWay().contains(PaymentWay.CREDIT.getUid())
                && checkTerminalUseDate(getTerminalEntity().getCreditTerminalEntity().getUseStartDay(),
                    getTerminalEntity().getCreditTerminalEntity().getUseEndDay(), baseTime)
                    && getTerminalEntity().getCreditTerminalEntity().getRemovedUid()
                    == RemovedUid.NOT_REMOVE.getUid())  {
               // 使用
                creditUseFlg = true;
            }
        } catch (ObjectNotFoundException e) {
           // 論理削除されている場合ObjectNotFoundExceptionが発生するので未使用とする
        }
        return creditUseFlg;
    }

    /**<p>銀聯利用フラグを判定する。</p>
    *
    * @param baseTime 現在時刻
    * @return true：使用  false：未使用
    */
    protected boolean isGinrenTerminalUseFlg(String baseTime) {

        boolean ginrenUseFlg = false;

        // 銀聯利用フラグ
        try {
            if (getTerminalEntity().getGinrenTerminalEntity() != null
                && getPaymentWay().contains(PaymentWay.GINREN.getUid())
                 && checkTerminalUseDate(getTerminalEntity().getGinrenTerminalEntity().getUseStartDay(),
                getTerminalEntity().getGinrenTerminalEntity().getUseEndDay(), baseTime)
                && getTerminalEntity().getGinrenTerminalEntity().getRemovedUid()
                     == RemovedUid.NOT_REMOVE.getUid())  {
                // 使用
                ginrenUseFlg = true;
            }
        } catch (ObjectNotFoundException e) {
            // 論理削除されている場合ObjectNotFoundExceptionが発生するので未使用とする
        }
        return ginrenUseFlg;
    }

    /**<p>ハウスプリペイド利用フラグを判定する。</p>
    *
    * @param baseTime 現在時刻
    * @return true：使用  false：未使用
    */
    protected boolean isHousePrepaidTerminalUseFlg(String baseTime) {

        boolean housePrepaidUseFlg = false;

        // ハウスプリペイド利用フラグ
        try {
            if (getTerminalEntity().getHousePrepaidTerminalEntity() != null
                && getPaymentWay().contains(PaymentWay.HOUSE_PREPAID.getUid())
                 && checkTerminalUseDate(getTerminalEntity().getHousePrepaidTerminalEntity().getUseStartDay(),
                getTerminalEntity().getHousePrepaidTerminalEntity().getUseEndDay(), baseTime)
                && getTerminalEntity().getHousePrepaidTerminalEntity().getRemovedUid()
                     == RemovedUid.NOT_REMOVE.getUid())  {
                // 使用
                housePrepaidUseFlg = true;
            }
        } catch (ObjectNotFoundException e) {
            // 論理削除されている場合ObjectNotFoundExceptionが発生するので未使用とする
        }
        return housePrepaidUseFlg;
    }

    /**<p>ハウスポイント利用フラグを判定する。</p>
    *
    * @param baseTime 現在時刻
    * @return true：使用  false：未使用
    */
    protected boolean isHousePointTerminalUseFlg(String baseTime) {

        boolean housePointUseFlg = false;

        // ハウスポイント利用フラグ
        try {
            if (getTerminalEntity().getHousePrepaidTerminalEntity() != null
                && getPaymentWay().contains(PaymentWay.HOUSE_POINT.getUid())
                &&  checkTerminalUseDate(getTerminalEntity().getHousePointTerminalEntity().getUseStartDay(),
                getTerminalEntity().getHousePointTerminalEntity().getUseEndDay(), baseTime)
                && getTerminalEntity().getHousePointTerminalEntity().getRemovedUid()
                     == RemovedUid.NOT_REMOVE.getUid())  {
                // 使用
                housePointUseFlg = true;
            }
        } catch (ObjectNotFoundException e) {
            // 論理削除されている場合ObjectNotFoundExceptionが発生するので未使用とする
        }
        return housePointUseFlg;
    }

    /**<p>ponta利用フラグを判定する。</p>
    *
    * @param baseTime 現在時刻
    * @return true：使用  false：未使用
    */
    protected boolean isPontaTerminalUseFlg(String baseTime) {

        boolean pontaUseFlg = false;

        // ponta利用フラグ
        try {
            if (getTerminalEntity().getPontaTerminalEntity() != null
                && getPaymentWay().contains(PaymentWay.PONTA.getUid())
                &&  checkTerminalUseDate(getTerminalEntity().getPontaTerminalEntity().getUseStartDay(),
                getTerminalEntity().getPontaTerminalEntity().getUseEndDay(), baseTime)
                && getTerminalEntity().getPontaTerminalEntity().getRemovedUid()
                     == RemovedUid.NOT_REMOVE.getUid())  {
                // 使用
                pontaUseFlg = true;
            }
        } catch (ObjectNotFoundException e) {
            // 論理削除されている場合ObjectNotFoundExceptionが発生するので未使用とする
        }
        return pontaUseFlg;
    }

    /**<p>楽天ポイント利用フラグを判定する。</p>
    *
    * @param baseTime 現在時刻
    * @return true：使用  false：未使用
    */
    protected boolean isRakutenPointTerminalUseFlg(String baseTime) {

        boolean rakutenPointUseFlg = false;

        // 楽天ポイント利用フラグ
        try {
            if (getTerminalEntity().getRkPointTerminalEntity() != null
                && getPaymentWay().contains(PaymentWay.RAKUTEN_POINT.getUid())
                &&  checkTerminalUseDate(getTerminalEntity().getRkPointTerminalEntity().getUseStartDay(),
                getTerminalEntity().getRkPointTerminalEntity().getUseEndDay(), baseTime)
                && getTerminalEntity().getRkPointTerminalEntity().getRemovedUid()
                     == RemovedUid.NOT_REMOVE.getUid())  {
                // 使用
                rakutenPointUseFlg = true;
            }
        } catch (ObjectNotFoundException e) {
            // 論理削除されている場合ObjectNotFoundExceptionが発生するので未使用とする
        }
        return rakutenPointUseFlg;
    }

    /**<p>dポイント利用フラグを判定する。</p>
    *
    * @param baseTime 現在時刻
    * @return true：使用  false：未使用
    */
    protected boolean isDpointTerminalUseFlg(String baseTime) {

        boolean dPointUseFlg = false;

        // dポイント利用フラグ
        try {
            if (getTerminalEntity().getdPointTerminalEntity() != null
                && getPaymentWay().contains(PaymentWay.DPOINT_POINT.getUid())
                &&  checkTerminalUseDate(getTerminalEntity().getdPointTerminalEntity().getUseStartDay(),
                getTerminalEntity().getdPointTerminalEntity().getUseEndDay(), baseTime)
                && getTerminalEntity().getdPointTerminalEntity().getRemovedUid()
                     == RemovedUid.NOT_REMOVE.getUid())  {
                // 使用
                dPointUseFlg = true;
            }
        } catch (ObjectNotFoundException e) {
            // 論理削除されている場合ObjectNotFoundExceptionが発生するので未使用とする
        }
        return dPointUseFlg;
    }

    /**
     * <p>
     * 利用期間をチェックする。
     * </p>
     *
     * @param start 利用開始日
     * @param end  利用終了日
     * @param baseTime 現在時刻
     * @return true：有効、false：無効
     */
    protected boolean checkTerminalUseDate(Date start, Date end, String baseTime) {
        Date base = DateUtility.convertYYYYMMDDToDate(baseTime.substring(0, 8));
        // start < base かつ、(end > base または end == null)
        if (start.compareTo(base) == -1
            &&  (end == null  || end.compareTo(base) == 1)) {
            return true;
        }
        return false;
    }

    /**<p>
     * 決済サービス定数定義クラスの汎用フラグ値の反転処理。
     * true:1 → true:0
     * fauls:0 → fauls:1
     * </p>
     *
     * @param terminalUseFlg 端末利用フラグ
     * @return 反転したフラグ値
     */
    protected String reverseFlagProc(boolean terminalUseFlg) {
        if (terminalUseFlg) {
            return PaymentConst.Common.FLG_OFF;
        } else {
            return PaymentConst.Common.FLG_ON;
        }
    }

    /**<p>
     * IPアドレスをセグメント毎に0埋めし、3桁の値を結合する。
     * </p>
     *
     * @param ipAddress ソケットサーバーIPアドレス
     * @throws PaymentException 決済サービスエラー
     * @return bondipAddress IPアドレスの結合値
     */
    protected String ipAddressSplit(String ipAddress) throws PaymentException {
        String[] ipAddressSplit = ipAddress.split("\\.", 0);
        String buriedIpAddress = null;
        StringBuilder buf = new StringBuilder();
        for (String str : ipAddressSplit) {
            buriedIpAddress = String.format("%3s", str).replace(" ", "0");
            buf.append(buriedIpAddress);
        }
        String bondipAddress = buf.toString();
        return bondipAddress;
    }



    /**
     * 端末エンティティ。を取得します。
     * @return 端末エンティティ。
     */
    protected TerminalEntity getTerminalEntity() {
        return terminalEntity;
    }

    /**
     * 端末分類エンティティ。を取得します。
     * @return 端末分類エンティティ。
     */
    protected TerminalCategoryEntity getTerminalCategoryEntity() {
        return terminalCategoryEntity;
    }

    /**
     * 契約企業エンティティ。を取得します。
     * @return 契約企業エンティティ。
     */
    protected ClientCompanyEntity getClientCompanyEntity() {
        return clientCompanyEntity;
    }

    /**
     * 店舗エンティティ。を取得します。
     * @return 店舗エンティティ。
     */
    protected StoreEntity getStoreEntity() {
        return storeEntity;
    }

    /**
     * 所属エンティティ。を取得します。
     * @return 所属エンティティ。
     */
    protected DepartmentEntity getDepartmentEntity() {
        return departmentEntity;
    }

    /**
     * クレジット端末.を取得します。
     * @return クレジット端末.
     */
    protected CreditTerminalEntity getCreditTerminalEntity() {
        return creditTerminalEntity;
    }

    /**
     * 銀聯端末.を取得します。
     * @return 銀聯端末.
     */
    protected GinrenTerminalEntity getGinrenTerminalEntity() {
        return ginrenTerminalEntity;
    }

    /**
     * ハウスプリペイド端末.を取得します。
     * @return ハウスプリペイド端末.
     */
    protected HousePrepaidTerminalEntity getHousePrepaidTerminalEntity() {
        return housePrepaidTerminalEntity;
    }

    /**
     * ハウスポイント端末.を取得します。
     * @return ハウスポイント端末.
     */
    protected HousePointTerminalEntity getHousePointTerminalEntity() {
        return housePointTerminalEntity;
    }

    /**
     * Ponta端末.を取得します。
     * @return Ponta端末.
     */
    protected PontaTerminalEntity getPontaTerminalEntity() {
        return pontaTerminalEntity;
    }

    /**
     * 楽天ポイント端末.を取得します。
     * @return 楽天ポイント端末.
     */
    public RkPointTerminalEntity getRkPointTerminalEntity() {
        return rkPointTerminalEntity;
    }

    /**
     * dポイント端末.を取得します。
     * @return dポイント端末.
     */
    public DpointTerminalEntity getdPointTerminalEntity() {
        return dPointTerminalEntity;
    }

    /**
     * 決済手段.を取得します。
     * @return 決済手段.
     */
    public List<Integer> getPaymentWay() {
        return paymentWay;
    }

    /**
     * エラーコードマップ。を取得します。
     * @return エラーコードマップ。
     */
    protected HashMap<ErrorCodeMapKey, String> getErrorCodeMap() {
        return errorCodeMap;
    }

    /**
     * エラーコードマップ。を設定します。
     * @param errorCodeMap エラーコードマップ。
     */
    protected void setErrorCodeMap(HashMap<ErrorCodeMapKey, String> errorCodeMap) {
        this.errorCodeMap = errorCodeMap;
    }

}
