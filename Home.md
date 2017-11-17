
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
