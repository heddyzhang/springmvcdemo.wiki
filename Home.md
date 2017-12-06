package jp.co.dnp.pssgw.payment.gw.service.paylogic.credit;

import jp.co.dnp.pssgw.payment.core.db.dao.tenant.KeepCardDao;
import jp.co.dnp.pssgw.payment.core.db.entity.tenant.KeepCardEntity;
import jp.co.dnp.pssgw.payment.core.db.session.DatabaseSession;
import jp.co.dnp.pssgw.payment.core.util.encrypt.EncryptUtility;
import jp.co.dnp.pssgw.payment.gw.PaymentException;
import jp.co.dnp.pssgw.payment.gw.PaymentRequest;
import jp.co.dnp.pssgw.payment.gw.PaymentResponse;
import jp.co.dnp.pssgw.payment.gw.constants.PaymentErrorCode;
import jp.co.dnp.pssgw.payment.gw.constants.PaymentValidators;
import jp.co.dnp.pssgw.payment.gw.logger.PaymentLogger;
import jp.co.dnp.pssgw.payment.gw.service.paylogic.credit.util.CertificationCode;

import org.hibernate.HibernateException;

/**
 * <p>
 * 非対面（カード操作）クレジット決済ロジッククラス。
 * </p>
 *
 * @author cC20040
 */
public abstract class PaymentLogicWebCardManagementCredit extends
    PaymentLogicWebCredit {

    /** ロガー. */
    private PaymentLogger logger = PaymentLogger.getLogger(getClass());

    private KeepCardDao keepCardDao = null;

    /**
     * ハイフン削除済カード番号.
     * 非対面決済手段層では決済共通リクエストのカード番号は直接参照しない
     */
    private String editCardNo;

    /**
     * <p>
     * コンストラクタ。
     * </p>
     *
     * @author cC20040
     *
     * @param databaseSession データベースセッション
     */
    public PaymentLogicWebCardManagementCredit(DatabaseSession databaseSession) {
        super(databaseSession);
    }

    /**
     * <p>
     * 決済共通レスポンス情報（レスポンスの空文字初期化）の設定。
     * </p>
     *
     * @param paymentResponse 決済共通レスポンス
     */
    protected abstract void initPaymentResponseEmpty(PaymentResponse paymentResponse);

    /**
     * <p>
     * 非対面（カード操作）クレジット決済共通ロジック。
     * </p>
     *
     * @author cC20040
     *
     * @param paymentRequest 決済共通リクエスト
     * @return 決済共通レスポンス
     * @throws PaymentException 決済サービス例外
     */
    @Override
    public PaymentResponse execute(PaymentRequest paymentRequest) throws PaymentException {

        PaymentResponse paymentResponse = new PaymentResponse();
        try {
            try {
                logger.info(START_LOGIC_MESSAGE + getClass().getSimpleName());

                // 決済共通レスポンス情報（レスポンスの空文字初期化）の設定。
                initPaymentResponseEmpty(paymentResponse);

                // OL踏襲カード番号ハイフン削除編集
                String cardNo = paymentRequest.getValue(PaymentRequest.Keys.Credit.PAN);
                if (PaymentValidators.NOT_EMPTY.validate(cardNo)) {
                    editCardNo = cardNo.replace("-", "");
                }

                // 店舗情報の存在・状態チェック
                // 例外：
                // ・店舗IDが存在しない。
                // ・店舗の店舗状態は有効になっていない。
                // ・所属の所属状態は使用中になっていない。
                // ・契約企業の契約企業状態は使用中になっていない。
                // ・端末の端末状態は使用中になっていない。
                // ・現在日付は端末の利用開始日、利用終了日の範囲以外場合。
                // ・現在日付はクレジット端末の利用開始日、利用終了日の範囲以外場合。
                findStoreByShopIDAndCheck(paymentRequest);

                // Hibernateのテナントスキーマ用Session用契約企業UIDをセットする
                setClientCompanyUid();

                // ■EX接続の許可チェック、お預かり機能利用許可チェック、カード認証チェック
                // 指定店舗がEX接続利用ありになっていない。（EX接続なし、1.0、1.1はエラー）
                // ・(SPE01003)カード情報お預かり機能の使用が許可されていない
                // (CDE00101)入力されたカード認証ハッシュの認証が失敗する。
                // カード認証ハッシュを計算し、入力情報（カード認証ハッシュ）と一致するか確認する
                checkKeepCard(paymentRequest);

                // リクエスト情報の入力チェック
                validateParam(paymentRequest);

                // ロジックコア実行
                executeLogic(paymentRequest, paymentResponse);

            } catch (HibernateException he) {
                throw new PaymentException(getDbErrorCd(), he);
            }
        } catch (PaymentException pe) {
            // トレースログ
            logger.log(pe);

            // エラーレスポンス
            setErrorResponse(paymentResponse, pe.getErrorCode());
        } finally {
            logger.info(END_LOGIC_MESSAGE + getClass().getSimpleName());

            // 決済共通レスポンス情報（必須項目）の設定
            initPaymentResponse(paymentRequest, paymentResponse);
        }
        return paymentResponse;
    }

    /**
     * <p>
     * クレジット決済ロジックコア。
     * </p>
     *
     * @author cC20040
     *
     * @param paymentRequest 決済共通リクエスト
     * @param paymentResponse 決済共通レスポンス
     * @throws PaymentException 決済サービス例外
     */
    protected abstract void executeLogic(PaymentRequest paymentRequest,
        PaymentResponse paymentResponse) throws PaymentException;

    /**
     * <p>
     * 入力パラメータチェック。
     * </p>
     *
     * @author cC20040
     *
     * @param paymentRequest 決済共通リクエスト
     * @throws PaymentException 入力パラメータチェックエラー
     */
    protected abstract void validateParam(PaymentRequest paymentRequest) throws PaymentException;

    /**<p>
     * DBエラーコードの取得。
     * </p>
     *
     * @return DBエラーコード
     */
    protected abstract String getDbErrorCd();

    /**
     * <p>
     * EX接続の許可チェック、お預かり機能利用許可チェック、 カード認証を行う。
     * </p>
     *
     * @author cC20040
     *
     * @param paymentRequest 決済共通リクエスト
     * @throws PaymentException 決済サービス例外
     */
    private void checkKeepCard(PaymentRequest paymentRequest) throws PaymentException {

        String shopId = paymentRequest.getValue(PaymentRequest.Keys.Credit.SHOPID);
        String cardId = paymentRequest.getValue(PaymentRequest.Keys.Credit.CARDID);
        String cardGuara = paymentRequest.getValue(PaymentRequest.Keys.Credit.CARDGUARA);
        String exConnectKey;

        // EX接続の許可チェック
        String ver = getExConVersion();
        // EX接続バージョンが”EX接続なし”、”EX接続バージョン1.0”、”EX接続バージョン1.1”の場合
        if (ver.equals(EX_CON_VER_NON) || ver.equals(EX_CON_VER_1_0)
            || ver.equals(EX_CON_VER_1_1)) {
            throw new PaymentException(PaymentErrorCode.Credit.OL_SPE01001);
        }

        // お預かり機能利用許可チェック
        if (!getWebStoreSettingEntity().isKeepCardUseFlg()) {
            throw new PaymentException(PaymentErrorCode.Credit.OL_SPE01003);
        }

        exConnectKey = decryptStoreSafeNull(getWebStoreSettingEntity().getWebapiExConKey());
        CertificationCode certificationCode = new CertificationCode(shopId);
        // カード認証
        if (!certificationCode.checkCardGuara(cardId, exConnectKey, cardGuara)) {
            throw new PaymentException(PaymentErrorCode.Credit.OL_CDE00101);
        }
    }

    /**
     * <p>
     * お預かりカード情報を取得する。
     * </p>
     *
     * @author cC20040
     *
     * @param cardId カードID
     * @return お預かりカード情報
     */
    protected KeepCardEntity findKeepCardByCardIDOnly(String cardId) {

        if (keepCardDao == null) {
            keepCardDao = new KeepCardDao(getTenantSession());
        }
        // DBからカードIDをキーにお預かり情報を取得する
        KeepCardEntity keepCardEntity = keepCardDao.findKeepCardByCardIDOnly(cardId);
        return keepCardEntity;
    }

    /**
     * <p>
     * お預かりカード情報を取得する。
     * </p>
     *
     * @author cC20040
     *
     * @param cardHolderId カードホルダID
     * @param cardNoEncryption 暗号化されたカード番号
     * @return お預かりカード情報
     */
    protected KeepCardEntity findKeepCardByCardHolderIdAndPan(String cardHolderId,
        String cardNoEncryption) {

        if (keepCardDao == null) {
            keepCardDao = new KeepCardDao(getTenantSession());
        }
        // DBからカードIDをキーにお預かり情報を取得する
        KeepCardEntity keepCardEntity = keepCardDao.findKeepCardByCardHolderIdAndPanOnly(cardHolderId,
            cardNoEncryption);
        return keepCardEntity;
    }

    /**
     * keepCardDaoを取得する。
     *
     * @author cC20040
     *
     * @return keepCardDao お預かりカード
     */
    public KeepCardDao getKeepCardDao() {
        return keepCardDao;
    }

    /**
     * <p>
     * カード番号を暗号化。
     * </p>
     *
     * @author cC20040
     *
     * @param pan 暗号化するカード番号
     * @return 暗号化されたカード番号
     */
    protected String getEncryptPan(String pan) {
        // カード番号（暗号化）
        EncryptUtility encryptUtility = new EncryptUtility(getCommonSession(),
            getClientCompanyUid());
        return encryptUtility.encryptPan(pan);
    }

    /**
     * ハイフン削除済カード番号を取得する。
     *
     * @return editCardNo
     */
    public String getEditCardNo() {
        return editCardNo;
    }

    /**
     * <p>
     * 決済共通レスポンス情報（必須項目）の設定。
     * </p>
     *
     * @author cC20040
     *
     * @param paymentRequest 決済共通リクエスト
     * @param paymentResponse 決済共通レスポンス
     */
    protected void initPaymentResponse(PaymentRequest paymentRequest,
        PaymentResponse paymentResponse) {
        // 決済共通レスポンス情報（必須項目）の設定
        // 店舗ID
        if (PaymentValidators.NOT_EMPTY.validate(paymentRequest.getValue(PaymentRequest.Keys.Credit.SHOPID))) {
            setPaymentResponse(paymentResponse,
                PaymentResponse.Keys.Credit.WEB_SHOPID,
                paymentRequest.getValue(PaymentRequest.Keys.Credit.SHOPID));
        }
    }
}

