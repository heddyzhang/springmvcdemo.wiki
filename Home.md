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
