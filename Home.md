package jp.co.dnp.pssgw.payment.core.db.dao.common;

import java.util.List;

import org.hibernate.Query;
import org.hibernate.Session;

import jp.co.dnp.pssgw.payment.core.db.entity.common.AffCardSettingDetailEntity;
import jp.co.dnp.pssgw.payment.core.db.entity.common.CreditPaymentTypeTimesEntity;
import jp.co.dnp.pssgw.payment.core.db.entity.common.MemStoreContrDetailEntity;

/**
 * <p>
 * 支払方法_分割回数操作クラス。
 * </p>
 *
 * @author cC22273
 */
public class CreditPaymentTypeTimesDao extends BaseCommonDao<CreditPaymentTypeTimesEntity> {

    /**
     * 支払方法_分割情報を取得するHQL.
     */
    private static final String FIND_CREDIT_PAY_TYPE_INST_HQL =
        " select cptt from CreditPaymentTypeTimesEntity as cptt"
        + " join cptt.creditPaymentTypeInstallmentEntity as cpti";

    /**
     * （提携カード）支払方法_分割情報を取得するHQLのWHERE句.
     */
    private static final String JOIN_AFF_INFO_HQL =
        " join cpti.affCardSettingEntity as acs"
        + " on acs.affCardSettingUid = :affCardSettingUid";

    /**
     * （非提携カード）支払方法_分割情報を取得するHQLのWHERE句.
     */
    private static final String JOIN_NOT_AFF_INFO_HQL =
        " join cpti.memberStoreContractEntity as msc"
        + " on msc.memberStoreContractUid = :memberStoreContractUid";

    /**
     * 支払方法_分割情報を取得するHQLのORDER_BY句.
     */
    private static final String ORDER_BY_CREDIT_PAY_TYPE_INST_HQL =
        "  order by cptt.paymentInstallmentTimes asc";

    /**
     * <p>
     * コンストラクタ。
     * </p>
     *
     * @param commonSession 共通スキーマセッション
     */
    public CreditPaymentTypeTimesDao(Session commonSession) {
        super(commonSession);
    }

    /**
     * <p>
     * 支払方法_分割情報を取得する
     *   ※  提携カード・非提携カードでHQLを切り替える.
     * </p>
     *
     * @author cC22273
     * @param settingUid 提携カード設定UID／加盟店契約UID
     * @param affCardFlg 提携カードフラグ
     * @return 支払方法_分割回数情報リスト
     */
    public List<CreditPaymentTypeTimesEntity> findCreditPaymentTypeInst(
        long settingUid, boolean affCardFlg) {

        Query q = null;

        if (affCardFlg) {
            // 提携カードの場合
            String hql = FIND_CREDIT_PAY_TYPE_INST_HQL + JOIN_AFF_INFO_HQL + ORDER_BY_CREDIT_PAY_TYPE_INST_HQL;
            q = getSession().createQuery(hql);
            q.setLong("affCardSettingUid", settingUid);

        } else {
            // 非提携カードの場合
            String hql = FIND_CREDIT_PAY_TYPE_INST_HQL + JOIN_NOT_AFF_INFO_HQL + ORDER_BY_CREDIT_PAY_TYPE_INST_HQL;
            q = getSession().createQuery(hql);
            q.setLong("memberStoreContractUid", settingUid);

        }

        // 取得するデータ
        @SuppressWarnings("unchecked")
        List<CreditPaymentTypeTimesEntity> result = (List<CreditPaymentTypeTimesEntity>) q.list();
        return result;
    }

}

package jp.co.dnp.pssgw.payment.gw.service.paylogic.credit2.impl;

import java.util.LinkedHashMap;
import java.util.List;
import java.util.Map;

import jp.co.dnp.pssgw.payment.core.db.dao.common.AffCardSettingDetailDao;
import jp.co.dnp.pssgw.payment.core.db.dao.common.AffiliatedCardDao;
import jp.co.dnp.pssgw.payment.core.db.dao.common.CreditPaymentTypeTimesDao;
import jp.co.dnp.pssgw.payment.core.db.dao.common.MemStoreContrDetailDao;
import jp.co.dnp.pssgw.payment.core.db.entity.common.AffCardBinSettingEntity;
import jp.co.dnp.pssgw.payment.core.db.entity.common.AffCardSettingDetailEntity;
import jp.co.dnp.pssgw.payment.core.db.entity.common.CreditCardCoEntity;
import jp.co.dnp.pssgw.payment.core.db.entity.common.CreditPaymentTypeTimesEntity;
import jp.co.dnp.pssgw.payment.core.db.entity.common.MemStoreContrDetailEntity;
import jp.co.dnp.pssgw.payment.core.db.session.DatabaseSession;
import jp.co.dnp.pssgw.payment.gw.PaymentException;
import jp.co.dnp.pssgw.payment.gw.PaymentRequest;
import jp.co.dnp.pssgw.payment.gw.PaymentResponse;
import jp.co.dnp.pssgw.payment.gw.constants.PaymentErrorCode;
import jp.co.dnp.pssgw.payment.gw.constants.PaymentValidators;
import jp.co.dnp.pssgw.payment.gw.constants.enums.CreditPaymentType;
import jp.co.dnp.pssgw.payment.gw.constants.enums.DealType;
import jp.co.dnp.pssgw.payment.gw.constants.enums.OperateType;
import jp.co.dnp.pssgw.payment.gw.constants.enums.PaymentType;
import jp.co.dnp.pssgw.payment.gw.constants.enums.PaymentWay;
import jp.co.dnp.pssgw.payment.gw.constants.enums.RealDealStatus;
import jp.co.dnp.pssgw.payment.gw.logger.PaymentLogger;
import jp.co.dnp.pssgw.payment.gw.service.paylogic.credit2.PaymentLogicCreditCommons;
import jp.co.dnp.pssgw.payment.gw.service.paylogic.credit2.PaymentLogicRealCredit;
import jp.co.dnp.pssgw.payment.gw.service.util.FlgConvertUtil;

import org.apache.commons.collections.CollectionUtils;
import org.hibernate.HibernateException;

/**
 * <p>
 * カード支払方法参照ロジック。
 * </p>
 *
 * @author cC22273
 */
public final class PaymentLogicCreditCardPayMeansReferenceImpl extends
    PaymentLogicRealCredit {

    /** 支払方法の種類上限。 */
    private static final  int MAX_PAY_TYPE_SIZE = 5;

    /** 分割支払可能回数の種類上限。 */
    private static final  int MAX_INST_TIME_SIZE = 20;

    /** ロガー。 */
    private PaymentLogger logger =
        PaymentLogger.getLogger(PaymentLogicCreditCardPayMeansReferenceImpl.class);

    /**
     * <p>
     * コンストラクタ。
     * </p>
     *
     * @param databaseSession データベースセッション
     */
    public PaymentLogicCreditCardPayMeansReferenceImpl(DatabaseSession databaseSession) {
        super(databaseSession);
    }

    /**
     * <p>
     * カード支払い方法参照メインロジック。
     * ※ 通信履歴の出力など一部カード支払方法参照では不要な処理が存在するため、executeメソッドを再実装
     * </p>
     *
     * @author cC22273
     *
     * @param paymentRequest 決済共通リクエスト
     * @return 決済共通レスポンス
     * @throws PaymentException 決済サービス例外
     */
    @Override
    public PaymentResponse execute(PaymentRequest paymentRequest) throws PaymentException {

        PaymentResponse paymentResponse = new PaymentResponse();

        try {
            logger.info(START_LOGIC_MESSAGE + getClass().getSimpleName());

            // 決済共通レスポンス情報（必須項目）の設定
            initPaymentResponse(paymentRequest, paymentResponse);

            // リクエスト情報の入力チェック
            logger.info("決済共通リクエスト情報の入力チェック");
            String errorCode = validateParam(paymentRequest);

            if (!PaymentErrorCode.isSuccess(errorCode)) {
                logger.log(errorCode);
                paymentResponse.putValue(PaymentResponse.Keys.Credit.IDENTIFICATIONCODE,
                    errorCode);
                return paymentResponse;
            }

            // 端末情報の有効性チェック
            checkTerminalInfo(paymentRequest);

            // 属性情報の問合せ
            inquiryAttributeInfo(getTerminalEntity().getTerminalUid());

            try {
                // ロジックコア実行
                executeLogic(paymentRequest, paymentResponse);
            } catch (HibernateException e) {
                logger.log(getDbErrorCd(), e);
                paymentResponse.putValue(PaymentResponse.Keys.Credit.IDENTIFICATIONCODE,
                    getDbErrorCd());
            } catch (PaymentException e) {
                logger.log(e);
                paymentResponse.putValue(PaymentResponse.Keys.Credit.IDENTIFICATIONCODE,
                    e.getErrorCode());
            }
            return paymentResponse;
        } catch (HibernateException e) {
            logger.log(getDbErrorCd(), e);
            paymentResponse.putValue(PaymentResponse.Keys.Credit.IDENTIFICATIONCODE,
                getDbErrorCd());
            return paymentResponse;
        } catch (PaymentException e) {
            logger.log(e);
            paymentResponse.putValue(PaymentResponse.Keys.Credit.IDENTIFICATIONCODE,
                e.getErrorCode());
            return paymentResponse;
        } finally {
            logger.info(END_LOGIC_MESSAGE + getClass().getSimpleName());
        }

    }

    @Override
    protected String getDbErrorCd() {
        return PaymentErrorCode.Credit.ERR_PAY_MEANS_REFERENCE_DB_ERROR;
    }

    @Override
    protected PaymentType getPaymentType() {
        return PaymentType.CREDIT;
    }

    @Override
    protected PaymentWay getPaymentWay() {
        return PaymentWay.CREDIT;
    }

    @Override
    protected OperateType getOperateType() {
        return OperateType.CREDIT_AUTHORI_IC_AUTH_REQUEST;
    }

    @Override
    protected RealDealStatus getRealDealStatus() {
        return RealDealStatus.AUTH;
    }

    @Override
    protected DealType getDealType() {
        return DealType.AUTH;
    }

    @Override
    protected String getInsettDealHistoryUniqueConstraintErrorCode() {
        // カード支払方法参照では取引履歴の挿入は行わない
        return null;
    }

    @Override
    protected void executeLogic(PaymentRequest paymentRequest,
        PaymentResponse paymentResponse) throws PaymentException {

        // 端末ID
        String termId = getTerminalEntity().getTerminalId();

        // カード会社情報の問合わせ
        // TODO #369 チェックID：C3-001、C3-002は不要？
        CreditCardCoEntity creditCardCoEntity = getCreditCardCoEntityInfo(
            paymentRequest.getValue(PaymentRequest.Keys.Credit.PAN),
            termId, false, null);

        // 応答項目のセット（ボディ部（固有））
        setBodyResponse(paymentResponse, creditCardCoEntity);

        // 店舗UIDの取得
        Long storeUid = getStoreEntity().getStoreUid();

        // 該当するBINレンジの提携カード情報を取得
        AffCardBinSettingEntity binRangeInfo = getBinRangeAffInfo(
            paymentRequest.getValue(PaymentRequest.Keys.Credit.TERMINALID),
            paymentRequest.getValue(PaymentRequest.Keys.Credit.PAN),
            storeUid);

        // カード会社UID
        long creditCardCoUid = creditCardCoEntity.getCreditCardCoUid();

        // BINレンジ判定
        if (binRangeInfo != null) {
            // 提携カード支払方法の問合せ
            List<AffCardSettingDetailEntity> affCardSettingDetailList = findAffCardPayment(storeUid,
                creditCardCoUid, binRangeInfo.getAffiliatedCardEntity().getAffiliatedCardUid());

            //  応答項目のセット（提携カード_支払方法（最大5種））
            setAffCardPayTypeResponse(paymentResponse, affCardSettingDetailList);

            // 支払方法_分割情報の取得
            for (AffCardSettingDetailEntity entity : affCardSettingDetailList) {
                if (CreditPaymentType.BONUS_COMB.getUid() == entity.getCreditPaymentTypeUid()
                    || CreditPaymentType.INSTALLMENT.getUid() == entity.getCreditPaymentTypeUid()) {

                    // 支払区分に"31"、"61"が含まれている場合に分割回数の問合せを実施
                    List<CreditPaymentTypeTimesEntity> creditPaymentTypeTimesList = findCreditPayTypeTime(
                            entity.getAffCardSettingEntity().getAffCardSettingUid(),
                            true);

                    // 応答項目のセット（分割支払可能回数指定、支払開始月）
                    setCreditPaymentTypeTimesResponse(
                        paymentResponse,
                        creditPaymentTypeTimesList,
                        entity.getCreditPaymentTypeUid());

                    // 提携カードUIDを条件に支払方法を問合せているため、分割回数の問合せは1回でOK
                    break;
                }
            }

        } else {
            // 非提携カード支払方法の問合せ
            List<MemStoreContrDetailEntity> memStoreContrDetailList = findNotAffCardPayment(storeUid, creditCardCoUid);

            //  応答項目のセット（非提携カード_支払方法（最大5種））
            setNotAffCardPayTypeResponse(paymentResponse, memStoreContrDetailList);

            // 支払方法_分割情報の取得
            for (MemStoreContrDetailEntity entity : memStoreContrDetailList) {
                if (CreditPaymentType.BONUS_COMB.getUid() == entity.getCreditPaymentTypeUid()
                    || CreditPaymentType.INSTALLMENT.getUid() == entity.getCreditPaymentTypeUid()) {

                    // 支払区分に"31"、"61"が含まれている場合に分割回数の問合せを実施
                    List<CreditPaymentTypeTimesEntity>   creditPaymentTypeTimesList = findCreditPayTypeTime(
                            entity.getMemberStoreContractEntity().getMemberStoreContractUid(),
                            false);

                    // 応答項目のセット（分割支払可能回数指定、支払開始月）
                    setCreditPaymentTypeTimesResponse(
                        paymentResponse,
                        creditPaymentTypeTimesList,
                        entity.getCreditPaymentTypeUid());

                    // 加盟店契約UIDを条件に支払方法を問合せているため、分割回数の問合せは1回でOK
                    break;
                }
            }
        }

        // 結果コードを正常でセット
        paymentResponse.putValue(PaymentResponse.Keys.Credit.IDENTIFICATIONCODE,
            PaymentErrorCode.SUCCESS);

    }

    @Override
    protected void initPaymentResponse(PaymentRequest paymentRequest,
        PaymentResponse paymentResponse) {

        // Header設定
        setResponseCommon(paymentRequest, paymentResponse);

    }

    @Override
    protected String validateParam(PaymentRequest paymentRequest) {

        // [カード番号]が未入力の場合
        String cardNum = paymentRequest.getValue(PaymentRequest.Keys.Credit.PAN);
        if (!PaymentValidators.NOT_EMPTY.validate(cardNum)) {
            return PaymentErrorCode.Credit.ERR_PAY_MEANS_REFERENCE_REQUEST_PAN_EMPTY;
        }

        // [カード番号が]10桁から16桁以外の場合
        if (!PaymentValidators.Credit2.PAN_REAL.validateLength(cardNum)) {
            return PaymentErrorCode.Credit.ERR_PAY_MEANS_REFERENCE_REQUEST_LENGTH;
        }

        return PaymentErrorCode.SUCCESS;
    }

    @Override
    protected String getCheckTerminalInfoErrorCode() {
        return PaymentErrorCode.Credit.ERR_PAY_MEANS_REFERENCE_TERMINAL_NOT_EXIST;
    }

    @Override
    protected String getCheckTerminalUseStartErrorCode() {
        return PaymentErrorCode.Credit.ERR_PAY_MEANS_REFERENCE_OUT_OF_TERM_START;
    }

    @Override
    protected String getCheckTerminalUseEndErrorCode() {
        return PaymentErrorCode.Credit.ERR_PAY_MEANS_REFERENCE_OUT_OF_TERM_END;
    }

    /**
     * <p>
     * 決済共通レスポンス情報（ボディ部（固有））の設定。
     * </p>
     *
     * @param paymentResponse 決済共通レスポンス
     * @param creditCardCoEntity カード会社情報
     */
    private void setBodyResponse(PaymentResponse paymentResponse,
        CreditCardCoEntity creditCardCoEntity) {

        // 被仕向会社コード
        paymentResponse.putValue(PaymentResponse.Keys.Credit.INDCCOMP_CODE,
            creditCardCoEntity.getMemberStoreCoCd());

        // レシート印字用カード会社名
        paymentResponse.putValue(PaymentResponse.Keys.Credit.RECEIPT_COMPANY_NAME,
            creditCardCoEntity.getReceiptCreditCardCoName());

        // KID
        paymentResponse.putValue(PaymentResponse.Keys.Credit.KID,
            String.valueOf(creditCardCoEntity.getKid()));

    }

    /**
     * <p>
     * 決済共通レスポンス情報（提携カード_支払方法）の設定。
     * </p>
     *
     * @param paymentResponse 決済共通レスポンス
     * @param affCardSettingDetailList 提携カード支払方法情報リスト
     */
    private void setAffCardPayTypeResponse(PaymentResponse paymentResponse,
        List<AffCardSettingDetailEntity> affCardSettingDetailList) {

        int keyNumber = 1;  // レスポンスキー接尾辞（最大5まで）
        int payTypeCnt = 0; // 支払方法件数

        // 支払方法1～5
        for (AffCardSettingDetailEntity detailList : affCardSettingDetailList) {
            paymentResponse.putValue(PaymentResponse.Keys.Credit.PAYMENT_CODE,
                keyNumber,
                detailList.getCreditPaymentTypeUid().toString());

            payTypeCnt++;
            keyNumber++;
        }

        // 支払方法が6件以上取得できた場合、ログを出力
        if (MAX_PAY_TYPE_SIZE < payTypeCnt) {
            logger.info("支払方法が6種類以上取得されました（取得件数：" + payTypeCnt + "）");
        }
    }

    /**
     * <p>
     * 決済共通レスポンス情報（非提携カード_支払方法）の設定。
     * </p>
     *
     * @param paymentResponse 決済共通レスポンス
     * @param notAffCardSettingDetailList 非提携カード支払方法情報リスト
     */
    private void setNotAffCardPayTypeResponse(PaymentResponse paymentResponse,
        List<MemStoreContrDetailEntity> memStoreContrDetailList) {

        int keyNumber = 1;  // レスポンスキー接尾辞（最大5まで）
        int payTypeCnt = 0; // 支払方法件数

        // 支払方法1～5
        for (MemStoreContrDetailEntity detailList : memStoreContrDetailList) {
            paymentResponse.putValue(PaymentResponse.Keys.Credit.PAYMENT_CODE,
                keyNumber,
                detailList.getCreditPaymentTypeUid().toString());

            payTypeCnt++;
            keyNumber++;
        }

        // 支払方法が6件以上取得できた場合、ログを出力
        if (MAX_PAY_TYPE_SIZE < payTypeCnt) {
            logger.info("支払方法が6種類以上取得されました（取得件数：" + payTypeCnt + "）");
        }
    }

    /**
     * <p>
     * 決済共通レスポンス情報（分割支払可能回数指定、支払開始月）の設定。
     * </p>
     *
     * @param paymentResponse 決済共通レスポンス
     * @param creditPaymentTypeTimesList 支払方法_分割情報リスト
     * @param creditPaymentTypeUid 支払区分
     */
    private void setCreditPaymentTypeTimesResponse(PaymentResponse paymentResponse,
        List<CreditPaymentTypeTimesEntity> creditPaymentTypeTimesList,
        Integer creditPaymentTypeUid) {

        boolean creditPaymentInstFlg = false;  // 分割支払可能回数制御区分
        int keyNumber = 1; // レスポンスキー接尾辞（最大20まで）
        int instTimesCnt = 0; // 分割支払可能回数件数
        Map<Integer, String> param = new LinkedHashMap<>();

        for (CreditPaymentTypeTimesEntity entity : creditPaymentTypeTimesList) {
            // 分割支払可能回数制御区分
            creditPaymentInstFlg = entity
                .getCreditPaymentTypeInstallmentEntity().isCreditPaymentInstallment();
            paymentResponse.putValue(PaymentResponse.Keys.Credit.INSTALLMENT_CONTROLL_TYPE,
                FlgConvertUtil.convertFlag(creditPaymentInstFlg));

            if (creditPaymentInstFlg) {
                // 分割支払可能回数1～20
                // すでに 設定した支払可能回数が設定されていたら、設定しない
                if (!(param.containsValue(String.valueOf(entity.getPaymentInstallmentTimes())))) {
                    paymentResponse.putValue(PaymentResponse.Keys.Credit.INSTALLMENTS_TIMES,
                        keyNumber,
                        String.valueOf(entity.getPaymentInstallmentTimes()));

                    param.put(keyNumber,
                        String.valueOf(entity.getPaymentInstallmentTimes()));  // 設定済み支払可能回数チェック用

                    instTimesCnt++;
                    keyNumber++;
                }
            }

            if (CreditPaymentType.BONUS_COMB.getUid() == creditPaymentTypeUid) {
                // 支払区分="31"のレコードの支払開始月入力フラグの値を一度だけセット
                if (!(paymentResponse.containsKey(PaymentResponse.Keys.Credit.PAYMENT_START_MONTH31))) {

                    paymentResponse.putValue(PaymentResponse.Keys.Credit.PAYMENT_START_MONTH31,
                        FlgConvertUtil.convertFlag(entity.getCreditPaymentTypeInstallmentEntity()
                            .isCreditPaymentStartMonth()));

                }
            }

            if (CreditPaymentType.INSTALLMENT.getUid() == creditPaymentTypeUid) {
                // 支払区分="61"のレコードの支払開始月入力フラグの値を一度だけセット
                if (!(paymentResponse.containsKey(PaymentResponse.Keys.Credit.PAYMENT_START_MONTH61))) {

                    paymentResponse.putValue(PaymentResponse.Keys.Credit.PAYMENT_START_MONTH61,
                        FlgConvertUtil.convertFlag(entity.getCreditPaymentTypeInstallmentEntity()
                            .isCreditPaymentStartMonth()));

                }
            }
        }

        // 分割支払可能回数が21件以上取得できた場合、ログを出力
        if (MAX_INST_TIME_SIZE < instTimesCnt) {
            logger.info("分割支払可能回数が21種類以上取得されました（取得件数：" + instTimesCnt + "）");
        }
    }


    /**<p>
     * [決済共通リクエスト.カード番号]に該当するBINレンジの提携カード情報を取得する。
     * </p>
     *
     * @param termId 端末ID
     * @param cardNum カード番号
     * @param storeUid 店舗UID
     * @return 該当するBINレンジの提携カード情報（該当なしの場合はnull）
     * @throws PaymentException 決済サービス例外
     */
    private AffCardBinSettingEntity  getBinRangeAffInfo(String termId,
        String cardNum, Long storeUid) throws PaymentException {

        // 提携カード情報の取得
        AffiliatedCardDao affiliatedCardDao = new AffiliatedCardDao(getCommonSession());
        List<AffCardBinSettingEntity> affiliatedList =
            affiliatedCardDao.findAffiliatedCardByStoreId(
                storeUid,
                false);

        for (AffCardBinSettingEntity entity : affiliatedList) {
            // BINレンジ(From)をカード番号の桁数で0パディング
            String binFrom =
                PaymentLogicCreditCommons.convertBinFormatFrom(cardNum.length(), entity.getBinRangeFrom());
            // BINレンジ(To)をカード番号の桁数で9パディング
            String binTo =
                PaymentLogicCreditCommons.convertBinFormatTo(cardNum.length(), entity.getBinRangeTo());

            // BINレンジチェック
            if (0 <= cardNum.compareTo(binFrom) && cardNum.compareTo(binTo) <= 0) {
                  // 仕向け先が特定できた時点で特定した情報をリターン
                return entity;
            }
        }
        // BINレンジ該当なし
        return null;
    }

    /**<p>
     * 提携カード支払方法情報を取得する。
     * </p>
     *
     * @param storeUid 店舗UID
     * @param cardCoUid カード会社UID
     * @param affiliatedCardUid 提携カードUID
     * @return 提携カード支払情報リスト
     * @throws PaymentException 決済サービス例外
     */
    private List<AffCardSettingDetailEntity> findAffCardPayment(Long storeUid,
        long cardCoUid, long affiliatedCardUid) throws PaymentException {

        List<AffCardSettingDetailEntity> resultList = null;

        // 支払方法の問合せ
        AffCardSettingDetailDao affCardSettingDetailDao =
            new AffCardSettingDetailDao(getCommonSession());
        resultList =
            affCardSettingDetailDao
                .findAffCardPayment(storeUid,
                    cardCoUid,
                    affiliatedCardUid);

     // 提携カード支払情報が存在しない場合エラー
        if (CollectionUtils.isEmpty(resultList)) {
            throw new PaymentException(
                PaymentErrorCode.Credit.ERR_PAY_MEANS_REFERENCE_AFFILIATED_CARD_NOT_EXIST);
        }
        return resultList;
    }

    /**<p>
     * 非提携カード支払情報を取得する。
     * </p>
     *
     * @param storeUid 店舗UID
     * @param cardCoUid カード会社UID
     * @return 非提携カード支払情報リスト
     * @throws PaymentException 決済サービス例外
     */
    private List<MemStoreContrDetailEntity> findNotAffCardPayment(long storeUid,
        long cardCoUid) throws PaymentException {

        List<MemStoreContrDetailEntity> resultList = null;

        // 支払方法の問合せ
        MemStoreContrDetailDao memStoreContrDetailDao =
            new MemStoreContrDetailDao(getCommonSession());
        resultList =
            memStoreContrDetailDao
                .findNotAffCardPayment(storeUid, cardCoUid, false);

        // 非提携カード支払情報が存在しない場合エラー
        if (CollectionUtils.isEmpty(resultList)) {
            throw new PaymentException(
                PaymentErrorCode.Credit.ERR_PAY_MEANS_REFERENCE_NOT_AFFILIATED_CARD_NOT_EXIST);
        }
        return resultList;

    }

    /**
     * <p>
     * 支払方法_分割情報を取得する。
     * </p>
     *
     * @param settingUid 提携カード設定UID（提携カード）／加盟店契約UID（非提携カード）
     * @param affCardFlg 提携カードフラグ
     * @return 支払方法_分割情報
     * @throws PaymentException 決済サービス例外
     */
    private List<CreditPaymentTypeTimesEntity> findCreditPayTypeTime(long settingUid,
        boolean affCardFlg) throws PaymentException {

        List<CreditPaymentTypeTimesEntity> result = null;

        // 支払方法_分割情報の問合せ
        CreditPaymentTypeTimesDao  creditPaymentTypeTimesDao =
            new CreditPaymentTypeTimesDao(getCommonSession());
        result =
            creditPaymentTypeTimesDao
                .findCreditPaymentTypeInst(settingUid, affCardFlg);

        // 支払方法_分割情報が存在しない場合エラー
        if (CollectionUtils.isEmpty(result)) {
            throw new PaymentException(
                PaymentErrorCode.Credit.ERR_PAY_MEANS_REFERENCE_PAYMENT_INST_EXIST);
        }
        return result;
    }


}
