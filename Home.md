package jp.co.dnp.pssgw.payment.core.db.dao.common;

import java.util.List;

import jp.co.dnp.pssgw.payment.core.db.entity.common.AffCardSettingDetailEntity;
import jp.co.dnp.pssgw.payment.gw.constants.enums.RemovedUid;

import org.hibernate.Query;
import org.hibernate.Session;

/**
 * <p>
 * 提携カード設定詳細テーブル操作クラス.
 * </p>
 *
 * @author cC15672
 */
public class AffCardSettingDetailDao extends BaseCommonDao<AffCardSettingDetailEntity> {

    /**
     * 店舗UIDからから提携カード設定詳細を取得するHQL.
     */
    private static final String FIND_AFF_CARD_SETTING_DETAIL_BY_SHOPUID_HQL =
        " select acsd from AffCardSettingDetailEntity as acsd "
        + " join acsd.affCardSettingEntity as acs"
        + " on acs.removedUid = :removedUid"
        + " join acs.storeEntity as s"
        + " on s.storeUid = :storeUid"
        + " join acs.affiliatedCardEntity as ac on ac.affiliatedCardUid = :affiliatedCardUid"
        + " and ac.removedUid = :removedUid"
        + " join acs.creditCardCoEntity as ccc"
        + " on ccc.memberStoreCoCd = :memberStoreCoCd"
        + " and ccc.removedUid = :removedUid"
        + " where acsd.creditPaymentTypeUid = :creditPaymentTypeUid ";

    /**
     * 提携カードの問合せ（店舗UID、カード会社UID、提携カードUIDから取得）.
     */
    private static final String FIND_AFF_CARD_PAYMENT_HQL =
        " select acsd from AffCardSettingDetailEntity as acsd "
        + " join acsd.affCardSettingEntity as acs"
        + " on acs.removedUid = :removedUid"
        + " join acs.storeEntity as s"
        + " on s.storeUid = :storeUid"
        + " join acs.affiliatedCardEntity as ac on ac.affiliatedCardUid = :affiliatedCardUid"
        + " and ac.removedUid = :removedUid"
        + " join acs.creditCardCoEntity as ccc"
        + " on ccc.creditCardCoUid = :creditCardCoUid"
        + " and ccc.removedUid = :removedUid"
        + " order by acsd.creditPaymentTypeUid asc";

    /**
     * 店舗UID,カード会社情報.カード会社UID,支払区分から提携カード設定詳細を取得するHQL.
     */
    private static final String FIND_AFF_CARD_SETTING_DETAIL_BY_SHOPUID_BY_KID_HQL =
        " select acsd from AffCardSettingDetailEntity as acsd "
        + " join acsd.affCardSettingEntity as acs"
        + " on acs.removedUid = :removedUid"
        + " join acs.storeEntity as store"
        + " on store.storeUid = :storeUid"
        + " where acs.creditCardCoEntity = :creditCardCoEntity"
        + " and acsd.creditPaymentTypeUid = :creditPaymentTypeUid ";

    /**
     * <p>
     * コンストラクタ。
     * </p>
     *
     * @param commonSession 共通スキーマセッション
     */
    public AffCardSettingDetailDao(Session commonSession) {
        super(commonSession);
    }

    /**
     * <p>
     * 店舗UIDと提携カードUIDから提携カード設定詳細を取得する.
     * </p>
     *
     * @param storeUid 店舗UID
     * @param affiliatedCardUid 提携カードUID
     * @param memberStoreCoCd 加盟店契約会社コード
     * @param creditPaymentTypeUid 支払区分UID
     * @return 提携カード設定詳細
     */
    public AffCardSettingDetailEntity findAffCardSettingDetailByStoreId(long storeUid,
        long affiliatedCardUid,
        String memberStoreCoCd,
        Integer creditPaymentTypeUid) {

        Query q = getSession().createQuery(FIND_AFF_CARD_SETTING_DETAIL_BY_SHOPUID_HQL);
        q.setLong("storeUid", storeUid);
        q.setLong("affiliatedCardUid", affiliatedCardUid);
        q.setString("memberStoreCoCd", memberStoreCoCd);
        q.setInteger("creditPaymentTypeUid", creditPaymentTypeUid);
        q.setLong("removedUid", RemovedUid.NOT_REMOVE.getUid());

        AffCardSettingDetailEntity affCardSettingDetailEntity = (AffCardSettingDetailEntity) q.uniqueResult(); // HQLの場合

        return affCardSettingDetailEntity;
    }

    /**
     * <p>
     * 提携カード情報の問合せ（店舗UID、カード会社UID、提携カードUIDから取得）.
     * </p>
     *
     * @param storeUid 店舗UID
     * @param creditCardCoUid カード会社UID
     * @param affiliatedCardUid 提携カードUID
     * @return 提携カード情報リスト
     */
    public List<AffCardSettingDetailEntity> findAffCardPayment(long storeUid,
        long creditCardCoUid,
        long affiliatedCardUid) {

        Query q = getSession().createQuery(FIND_AFF_CARD_PAYMENT_HQL);
        q.setLong("storeUid", storeUid);
        q.setLong("affiliatedCardUid", affiliatedCardUid);
        q.setLong("creditCardCoUid", creditCardCoUid);
        q.setLong("removedUid", RemovedUid.NOT_REMOVE.getUid());

        // 取得するデータ
        @SuppressWarnings("unchecked")
        List<AffCardSettingDetailEntity> result = (List<AffCardSettingDetailEntity>) q.list();
        return result;
    }

    /**
     * <p>
     * 店舗UID,カード会社情報.カード会社UID,支払区分から提携カード設定詳細を取得する.
     * </p>
     *
     * @param storeUid 店舗UID
     * @param creditCardCoUid カード会社UID
     * @param creditPaymentTypeUid 支払区分UID
     * @return 提携カード設定詳細
     */
    public AffCardSettingDetailEntity findAffCardSettingDetailByStoreIdByKid(
        long storeUid,
        long creditCardCoUid,
        Integer creditPaymentTypeUid) {

        Query q = getSession().createQuery(FIND_AFF_CARD_SETTING_DETAIL_BY_SHOPUID_BY_KID_HQL);
        q.setInteger("creditPaymentTypeUid", creditPaymentTypeUid);
        q.setLong("removedUid", RemovedUid.NOT_REMOVE.getUid());
        q.setLong("storeUid", storeUid);
        q.setLong("creditCardCoEntity", creditCardCoUid);

        AffCardSettingDetailEntity affCardSettingDetailEntity =
            (AffCardSettingDetailEntity) q.uniqueResult(); // HQLの場合

        return affCardSettingDetailEntity;
    }
}

package jp.co.dnp.pssgw.payment.gw.service.paylogic.credit2;

import java.math.BigInteger;
import java.util.ArrayList;
import java.util.Date;
import java.util.HashMap;
import java.util.List;
import java.util.Map;

import jp.co.dnp.pssgw.payment.core.db.dao.common.AffCardSettingDetailDao;
import jp.co.dnp.pssgw.payment.core.db.dao.common.AffiliatedCardDao;
import jp.co.dnp.pssgw.payment.core.db.dao.common.ClientCompanyDao;
import jp.co.dnp.pssgw.payment.core.db.dao.common.CreditCardCoBinSetDao;
import jp.co.dnp.pssgw.payment.core.db.dao.common.DepartmentDao;
import jp.co.dnp.pssgw.payment.core.db.dao.common.MemStoreContrDetailDao;
import jp.co.dnp.pssgw.payment.core.db.dao.common.MemberStoreContractDao;
import jp.co.dnp.pssgw.payment.core.db.dao.common.StoreDao;
import jp.co.dnp.pssgw.payment.core.db.dao.common.TerminalCategoryDao;
import jp.co.dnp.pssgw.payment.core.db.dao.common.TerminalDao;
import jp.co.dnp.pssgw.payment.core.db.dao.tenant.CommonRequestHistoryDao;
import jp.co.dnp.pssgw.payment.core.db.dao.tenant.CommonResponseHistoryDao;
import jp.co.dnp.pssgw.payment.core.db.dao.tenant.CreditCommHisReqDao;
import jp.co.dnp.pssgw.payment.core.db.dao.tenant.CreditCommHisResDao;
import jp.co.dnp.pssgw.payment.core.db.dao.tenant.RealDealHistoryDao;
import jp.co.dnp.pssgw.payment.core.db.dao.tenant.ServiceCommErrorHisDao;
import jp.co.dnp.pssgw.payment.core.db.dao.tenant.WebDealDao;
import jp.co.dnp.pssgw.payment.core.db.dao.tenant.WebDealHistoryDao;
import jp.co.dnp.pssgw.payment.core.db.dto.ClientCompanyDto;
import jp.co.dnp.pssgw.payment.core.db.dto.DepartmentDto;
import jp.co.dnp.pssgw.payment.core.db.dto.StoreDto;
import jp.co.dnp.pssgw.payment.core.db.dto.TerminalDto;
import jp.co.dnp.pssgw.payment.core.db.entity.common.AffCardBinSettingEntity;
import jp.co.dnp.pssgw.payment.core.db.entity.common.AffCardSettingDetailEntity;
import jp.co.dnp.pssgw.payment.core.db.entity.common.CreditCardCoBinSetEntity;
import jp.co.dnp.pssgw.payment.core.db.entity.common.CreditCardCoEntity;
import jp.co.dnp.pssgw.payment.core.db.entity.common.DepartmentEntity;
import jp.co.dnp.pssgw.payment.core.db.entity.common.MemStoreContrDetailEntity;
import jp.co.dnp.pssgw.payment.core.db.entity.common.MemberStoreContractEntity;
import jp.co.dnp.pssgw.payment.core.db.entity.common.StoreEntity;
import jp.co.dnp.pssgw.payment.core.db.entity.common.TerminalCategoryEntity;
import jp.co.dnp.pssgw.payment.core.db.entity.common.TerminalEntity;
import jp.co.dnp.pssgw.payment.core.db.entity.common.UserEntity;
import jp.co.dnp.pssgw.payment.core.db.entity.tenant.CommonRequestHistoryEntity;
import jp.co.dnp.pssgw.payment.core.db.entity.tenant.CommonResponseHisEntity;
import jp.co.dnp.pssgw.payment.core.db.entity.tenant.CreditCommHisReqEntity;
import jp.co.dnp.pssgw.payment.core.db.entity.tenant.CreditCommHisResEntity;
import jp.co.dnp.pssgw.payment.core.db.entity.tenant.RealDealHistoryEntity;
import jp.co.dnp.pssgw.payment.core.db.entity.tenant.ServiceCommErrorHisEntity;
import jp.co.dnp.pssgw.payment.core.db.entity.tenant.WebDealEntity;
import jp.co.dnp.pssgw.payment.core.db.entity.tenant.WebDealHistoryEntity;
import jp.co.dnp.pssgw.payment.core.hibernate.SequenceAccessorUtils;
import jp.co.dnp.pssgw.payment.core.util.CardNoUtility;
import jp.co.dnp.pssgw.payment.core.util.DBUtility;
import jp.co.dnp.pssgw.payment.core.util.DateUtility;
import jp.co.dnp.pssgw.payment.core.util.encrypt.EncryptUtility;
import jp.co.dnp.pssgw.payment.core.util.formatter.StringFormatter;
import jp.co.dnp.pssgw.payment.gw.PaymentException;
import jp.co.dnp.pssgw.payment.gw.PaymentRequest;
import jp.co.dnp.pssgw.payment.gw.PaymentResponse;
import jp.co.dnp.pssgw.payment.gw.constants.PaymentConst;
import jp.co.dnp.pssgw.payment.gw.constants.PaymentErrorCode;
import jp.co.dnp.pssgw.payment.gw.constants.PaymentValidators;
import jp.co.dnp.pssgw.payment.gw.constants.enums.ClientCompanyStatus;
import jp.co.dnp.pssgw.payment.gw.constants.enums.DepartmentStatus;
import jp.co.dnp.pssgw.payment.gw.constants.enums.OperateType;
import jp.co.dnp.pssgw.payment.gw.constants.enums.PaymentType;
import jp.co.dnp.pssgw.payment.gw.constants.enums.PaymentWay;
import jp.co.dnp.pssgw.payment.gw.constants.enums.Sequence;
import jp.co.dnp.pssgw.payment.gw.constants.enums.ServiceProvider;
import jp.co.dnp.pssgw.payment.gw.constants.enums.StoreStatus;
import jp.co.dnp.pssgw.payment.gw.constants.enums.TerminalStatus;
import jp.co.dnp.pssgw.payment.gw.logger.PaymentLogger;
import jp.co.dnp.pssgw.payment.gw.service.paymodule.credit.caps.params.CapsLog;
import jp.co.dnp.pssgw.payment.gw.service.paymodule.credit.caps.params.CapsRequestBase;
import jp.co.dnp.pssgw.payment.gw.service.paymodule.credit.caps.params.CapsResponseBase;
import jp.co.dnp.pssgw.payment.gw.service.paymodule.credit.mpi.params.MpiLog;
import jp.co.dnp.pssgw.payment.gw.service.paymodule.credit.mpi.params.MpiRequestBase;
import jp.co.dnp.pssgw.payment.gw.service.paymodule.credit.mpi.params.MpiResponseBase;

import org.apache.commons.collections.CollectionUtils;
import org.apache.commons.lang.StringUtils;
import org.hibernate.HibernateException;
import org.hibernate.Session;
import org.hibernate.Transaction;

/**
 * <p>
 * 決済手段クレジット共通.
 * </p>
 *
 * @author d317450
 */
public final class PaymentLogicCreditCommons {

    /**
     * 提携カードマップキー.
     */
    public static final String AFFILIATED_CARD_KEY = "AFFILIATED_CARD";

    /**
     * 加盟店番号マップキー.
     */
    public static final String MEMBER_STORE_CARD_KEY = "MEMBER_STORE_CARD_KEY";

    /**
     * 通常取引.
     */
    private static final List<OperateType> NORMAL_DEAL = new ArrayList<OperateType>();

    static {
        NORMAL_DEAL.add(OperateType.CREDIT_CAPTURE);
        NORMAL_DEAL.add(OperateType.CREDIT_AUTHORI_IC_AUTH_REQUEST);
        NORMAL_DEAL.add(OperateType.CREDIT_AUTHORI_ADVICE_DEAL_APPROVE);
        NORMAL_DEAL.add(OperateType.CREDIT_APPROVE_CAPTURE);
        NORMAL_DEAL.add(OperateType.CREDIT_AUTHORI_ADVICE_DEAL_REJECT_1);
        NORMAL_DEAL.add(OperateType.CREDIT_AUTHORI_ADVICE_DEAL_REJECT_2);
        NORMAL_DEAL.add(OperateType.CREDIT_GATHERING);
        NORMAL_DEAL.add(OperateType.CREDIT_WEB_AUTH);
        NORMAL_DEAL.add(OperateType.CREDIT_WEB_AUTH_CAPTURE);
        NORMAL_DEAL.add(OperateType.CREDIT_WEB_3D_SECURE_REGISTER_CONFIRM_RECEIPT);
        NORMAL_DEAL.add(OperateType.CREDIT_WEB_3D_SECURE_REGISTER_CONFIRM);
        NORMAL_DEAL.add(OperateType.CREDIT_WEB_3D_SECURE_AUTH_RESULT_CONFIRM);
        NORMAL_DEAL.add(OperateType.CREDIT_WEB_AUTH_CAPTURE_RESERVE);
        NORMAL_DEAL.add(OperateType.CREDIT_WEB_CAPTURE);
        NORMAL_DEAL.add(OperateType.CREDIT_WEB_CAPTURE_RESERVE);
    }

    /**
     * 取引取消.
     */
    private static final List<OperateType> DEAL_CANCEL = new ArrayList<OperateType>();

    static {
        DEAL_CANCEL.add(OperateType.CREDIT_CAPTURE_CANCEL);
        DEAL_CANCEL.add(OperateType.CREDIT_AUTHORI_ADVICE_DEAL_REJECT_1);
        DEAL_CANCEL.add(OperateType.CREDIT_AUTHORI_ADVICE_DEAL_REJECT_2);
        DEAL_CANCEL.add(OperateType.CREDIT_GATHERING_CANCEL);
        DEAL_CANCEL.add(OperateType.CREDIT_REQUEST_CANCEL);
        DEAL_CANCEL.add(OperateType.CREDIT_WEB_AUTH_REVOKE);
        DEAL_CANCEL.add(OperateType.CREDIT_WEB_CAPTURE_REVOKE);
        DEAL_CANCEL.add(OperateType.CREDIT_WEB_CAPTURE_RESERVE_REVOKE);
    }

    /**
     * 金額変更.
     */
    private static final List<OperateType> AMOUNT_CHANGE = new ArrayList<OperateType>();

    static {
        AMOUNT_CHANGE.add(OperateType.CREDIT_WEB_AUTH_AMOUNT_CHANGE);
        AMOUNT_CHANGE.add(OperateType.CREDIT_WEB_CAPTURE_AMOUNT_CHANGE);
    }


    /**
     * <p>
     * privateコンストラクタ。
     * </p>
     *
     * @author d317450
     *
     */
    private PaymentLogicCreditCommons() {
        // Nothing to do...
    }

    /**
     * <p>
     * 仕向け先判定（API-G0101-02）.
     * </p>
     *
     * @author cC13611
     * @param cardNo カード番号
     * @param termId 端末ID
     * @param isReal 対面フラグ
     * @param ginrenFlg 銀聯フラグ
     * @param commonSession コモンセッション
     * @return カード会社
     * @throws PaymentException 例外
     */
    public static CreditCardCoEntity dispachCardCompany(String cardNo,
        String termId,
        boolean isReal,
        boolean ginrenFlg,
        Session commonSession) throws PaymentException {

        try {
            // 必須チェック
            if (!PaymentValidators.NOT_EMPTY.validate(cardNo)) {
                throw new PaymentException(PaymentErrorCode.Credit.ERR_CMN_DISPACH_CARD_COMPANY_CARD_NO_EMPTY);
            }
            if (!PaymentValidators.NOT_EMPTY.validate(termId)) {
                throw new PaymentException(PaymentErrorCode.Credit.ERR_CMN_DISPACH_CARD_COMPANY_TERM_ID_EMPTY);
            }
            if (commonSession == null) {
                throw new PaymentException();
            }

            // 店舗UIDの問合せ
            TerminalDao terminalDao = new TerminalDao(commonSession);
            Long storeUid = terminalDao.findStoreUidByTerminalId(termId);

            // 存在しない場合、エラー
            if (storeUid == null) {
                throw new PaymentException(PaymentErrorCode.Credit.ERR_CMN_DISPACH_CARD_COMPANY_STORE_NO_RECORDS);
            }

            // 加盟店契約会社コードの問合せ
            CreditCardCoBinSetDao creditCardCoBinSetDao =
                new CreditCardCoBinSetDao(commonSession);
            List<CreditCardCoBinSetEntity> memberStoreCompanyCdList =
                creditCardCoBinSetDao.findMemberStoreCoCdByStoreIdAndCardNo(storeUid, ginrenFlg);

            // 0件の場合、エラー
            if (CollectionUtils.isEmpty(memberStoreCompanyCdList)) {
                throw new PaymentException(
                    PaymentErrorCode.Credit.ERR_CMN_DISPACH_CARD_COMPANY_MEMBER_STORE_MANY_RECORDS);
            }

            CreditCardCoEntity creditCardCompanyEntity = null;
            for (CreditCardCoBinSetEntity entity : memberStoreCompanyCdList) {
                // binレンジを19桁で0パディング
                String binFrom =
                    convertBinFormatFrom(cardNo.length(), entity.getBinRangeFrom());
                String binTo =
                    convertBinFormatTo(cardNo.length(), entity.getBinRangeTo());
                if (0 <= cardNo.compareTo(binFrom) && cardNo.compareTo(binTo) <= 0) {
                    creditCardCompanyEntity =
                        entity.getCreditCardCompanyEntity();
                    break;
                }
            }
            if (creditCardCompanyEntity == null) {
                if (isReal) {
                    throw new PaymentException(
                        PaymentErrorCode.Credit.ERR_CMN_DISPACH_CARD_COMPANY_BIN＿OUT_OF_RANGE_REAL);
                }
                throw new PaymentException(
                    PaymentErrorCode.Credit.ERR_CMN_DISPACH_CARD_COMPANY_BIN＿OUT_OF_RANGE_WEB);
            }

            return creditCardCompanyEntity;
        } catch (HibernateException he) {
            throw new PaymentException(PaymentErrorCode.Credit.ERR_CMN_DISPACH_CARD_COMPANY_DB_ERROR,
                he);
        }
    }

    /**
     * <p>
     * 仕向け先判定（KIDによるカード会社振り分け）.
     * </p>
     *
     * @author cC23281
     * @param kid KID
     * @param termId 端末ID
     * @param isReal 対面フラグ
     * @param ginrenFlg 銀聯フラグ
     * @param commonSession コモンセッション
     * @return カード会社
     * @throws PaymentException 例外
     */
    public static CreditCardCoEntity dispachCardCompanyByKid(String kid,
        String termId,
        boolean isReal,
        boolean ginrenFlg,
        Session commonSession) throws PaymentException {

        try {
            // 必須チェック
            if (!PaymentValidators.NOT_EMPTY.validate(kid)) {
                throw new PaymentException(PaymentErrorCode.Credit.ERR_CMN_DISPACH_CARD_COMPANY_BY_KID_KID_EMPTY);
            }
            if (!PaymentValidators.NOT_EMPTY.validate(termId)) {
                throw new PaymentException(PaymentErrorCode.Credit.ERR_CMN_DISPACH_CARD_COMPANY_BY_KID_TERM_ID_EMPTY);
            }
            if (commonSession == null) {
                throw new PaymentException();
            }

            // 店舗UIDの問合せ
            TerminalDao terminalDao = new TerminalDao(commonSession);
            Long storeUid = terminalDao.findStoreUidByTerminalId(termId);

            // 存在しない場合、エラー
            if (storeUid == null) {
                throw new PaymentException(
                    PaymentErrorCode.Credit.ERR_CMN_DISPACH_CARD_COMPANY_BY_KID_STORE_NO_RECORDS);
            }

            // 加盟店契約会社コードの問合せ
            MemberStoreContractDao memberStoreContractDao =
                new MemberStoreContractDao(commonSession);
            List<MemberStoreContractEntity> memberStoreCompanyCdList =
                memberStoreContractDao.findMemberStoreCoCdByStoreIdAndKid(kid, storeUid, ginrenFlg);

            // 0件の場合、エラー
            if (CollectionUtils.isEmpty(memberStoreCompanyCdList)) {
                throw new PaymentException(
                    PaymentErrorCode.Credit.ERR_CMN_DISPACH_CARD_COMPANY_BY_KID_MEMBER_STORE_MANY_RECORDS);
            }

            CreditCardCoEntity creditCardCompanyEntity = null;
            for (MemberStoreContractEntity entity : memberStoreCompanyCdList) {
                creditCardCompanyEntity =
                    entity.getCreditCardCoEntity();
                break;
            }

            return creditCardCompanyEntity;
        } catch (HibernateException he) {
            throw new PaymentException(PaymentErrorCode.Credit.ERR_CMN_DISPACH_CARD_COMPANY_BY_KID_DB_ERROR,
                he);
        }
    }

    /**
     * <p>
     * 提携先判定（API-G0101-03）.
     * </p>
     *
     * @param recvCoCode 加盟店契約会社コード
     * @param cardNo カード番号
     * @param paymentType 支払区分
     * @param termId 端末ID
     * @param ginrenFlg 銀聯フラグ
     * @param commonSession 共通スキーマセッション
     * @return 加盟店番号,提携カードフラグ（提携：true、非提携：false）
     * @throws PaymentException 例外
     */
    public static Map<String, Object> allianceDecision(String recvCoCode, String cardNo,
        String paymentType,
        String termId,
        boolean ginrenFlg,
        Session commonSession) throws PaymentException {

        try {
            Map<String, Object> allianceInfo = new HashMap<String, Object>();

            // 引数入力チェック
            validateAllianceDecision(recvCoCode, cardNo, paymentType, termId);

            // 店舗UIDの問い合わせ
            TerminalDao terminalDao = new TerminalDao(commonSession);
            Long storeUid = terminalDao.findStoreUidByTerminalId(termId);

            // 0件の場合、エラー
            if (storeUid == null) {
                throw new PaymentException(PaymentErrorCode.Credit.ERR_CMN_ALLIANCE_DECISION_STORE_NO_RECORDS);
            }

            // 提携カード加盟店番号取得
            AffCardSettingDetailEntity affCardSettingDetailEntity =
                checkAffiliatedCard(
                    recvCoCode,
                    cardNo,
                    paymentType,
                    storeUid,
                    ginrenFlg,
                    commonSession);

            if (affCardSettingDetailEntity != null) {
                allianceInfo.put(AFFILIATED_CARD_KEY,
                    affCardSettingDetailEntity.getAffCardSettingEntity()
                        .getAffiliatedCardEntity());
                allianceInfo.put(MEMBER_STORE_CARD_KEY,
                    affCardSettingDetailEntity.getMemberStoreNo());
            } else {
                // プロパー（非提携）カード加盟店番号取得
                String memberStoreNo =
                    checkProperCard(recvCoCode,
                        cardNo,
                        paymentType,
                        storeUid,
                        ginrenFlg,
                        commonSession);
                allianceInfo.put(MEMBER_STORE_CARD_KEY, memberStoreNo);
            }

            return allianceInfo;
        } catch (HibernateException he) {
            throw new PaymentException(PaymentErrorCode.Credit.ERR_CMN_ALLIANCE_DECISION_FOR_REAL_DB_ERROR,
                he);
        }
    }

    /**
     * <p>
     * 提携先判定（KIDによる提携カード判定）.
     * </p>
     *
     * @param paymentType 支払区分
     * @param termId 端末ID
     * @param ginrenFlg 銀聯フラグ
     * @param creditCardCoEntity カード会社情報
     * @param commonSession 共通スキーマセッション
     * @return 加盟店番号,提携カードフラグ（提携：true、非提携：false）
     * @throws PaymentException 例外
     */
    public static Map<String, Object> allianceDecisionByKid(
        String paymentType,
        String termId,
        boolean ginrenFlg,
        CreditCardCoEntity creditCardCoEntity,
        Session commonSession) throws PaymentException {

        try {
            Map<String, Object> allianceInfo = new HashMap<String, Object>();

            // 引数入力チェック
            validateAllianceDecisionByKid(paymentType, termId, creditCardCoEntity);

            // 店舗UIDの問い合わせ
            TerminalDao terminalDao = new TerminalDao(commonSession);
            Long storeUid = terminalDao.findStoreUidByTerminalId(termId);

            // 0件の場合、エラー
            if (storeUid == null) {
                throw new PaymentException(PaymentErrorCode.Credit.ERR_CMN_ALLIANCE_DECISION_BY_KID_STORE_NO_RECORDS);
            }

            // TODO #483 2件以上取得できた場合の挙動について
            // 提携カード加盟店番号取得
            AffCardSettingDetailEntity affCardSettingDetailEntity =
                checkAffiliatedCardByKid(
                    paymentType,
                    storeUid,
                    creditCardCoEntity,
                    ginrenFlg,
                    commonSession);

            if (affCardSettingDetailEntity != null) {
                allianceInfo.put(AFFILIATED_CARD_KEY,
                    affCardSettingDetailEntity.getAffCardSettingEntity()
                        .getAffiliatedCardEntity());
                allianceInfo.put(MEMBER_STORE_CARD_KEY,
                    affCardSettingDetailEntity.getMemberStoreNo());
            } else {
                // プロパー（非提携）カード加盟店番号取得
                String memberStoreNo =
                    checkProperCardByKid(
                        paymentType,
                        storeUid,
                        ginrenFlg,
                        creditCardCoEntity,
                        commonSession);
                allianceInfo.put(MEMBER_STORE_CARD_KEY, memberStoreNo);
            }

            return allianceInfo;
        } catch (HibernateException he) {
            throw new PaymentException(PaymentErrorCode.Credit.ERR_CMN_ALLIANCE_DECISION_BY_KID_FOR_REAL_DB_ERROR,
                he);
        }
    }

    /**
     * <p>
     * 提携先判定入力チェック. 内部処理なので、引数未設定時は発報対象
     * </p>
     *
     * @param cardNo カード番号
     * @param paymentType 支払区分
     * @param termId 端末ID
     * @throws PaymentException 決済サービス例外
     */
    private static void validateAllianceDecision(String recvCoCode,
        String cardNo,
        String paymentType,
        String termId) throws PaymentException {

        // 必須チェック：加盟店契約会社コード
        if (!PaymentValidators.NOT_EMPTY.validate(recvCoCode)) {
            throw new PaymentException(PaymentErrorCode.Credit.ERR_CMN_ALLIANCE_DECISION_RECV_CO_CODE_NO_EMPTY);
        }

        // 必須チェック：カード番号
        if (!PaymentValidators.NOT_EMPTY.validate(cardNo)) {
            throw new PaymentException(PaymentErrorCode.Credit.ERR_CMN_ALLIANCE_DECISION_CARD_NO_EMPTY);
        }

        // 必須チェック：支払区分
        if (!PaymentValidators.NOT_EMPTY.validate(paymentType)) {
            throw new PaymentException(PaymentErrorCode.Credit.ERR_CMN_ALLIANCE_DECISION_PAYMENT_TYPE_EMPTY);
        }

        // 必須チェック：端末ID
        if (!PaymentValidators.NOT_EMPTY.validate(termId)) {
            throw new PaymentException(PaymentErrorCode.Credit.ERR_CMN_ALLIANCE_DECISION_TERM_ID_EMPTY);
        }

    }

    /**
     * <p>
     * 提携先判定入力チェック. 内部処理なので、引数未設定時は発報対象
     * </p>
     *
     * @param paymentType 支払区分
     * @param termId 端末ID
     * @param creditCardCoEntity カード会社情報
     * @throws PaymentException 決済サービス例外
     */
    private static void validateAllianceDecisionByKid(
        String paymentType,
        String termId,
        CreditCardCoEntity creditCardCoEntity) throws PaymentException {

        // 必須チェック：支払区分
        if (!PaymentValidators.NOT_EMPTY.validate(paymentType)) {
            throw new PaymentException(PaymentErrorCode.Credit.ERR_CMN_ALLIANCE_DECISION_BY_KID_PAYMENT_TYPE_EMPTY);
        }

        // 必須チェック：端末ID
        if (!PaymentValidators.NOT_EMPTY.validate(termId)) {
            throw new PaymentException(PaymentErrorCode.Credit.ERR_CMN_ALLIANCE_DECISION_BY_KID_TERM_ID_EMPTY);
        }

        // 必須チェック：カード会社情報
        if (creditCardCoEntity == null) {
            throw new PaymentException(
                PaymentErrorCode.Credit.ERR_CMN_ALLIANCE_DECISION_BY_CREDIT_CARD_CO_ENTITY_EMPTY);
        }
    }

    /**
     * <p>
     * 提携カード加盟店番号取得.
     * </p>
     *
     * @param recvCoCode 加盟店契約会社コード
     * @param cardNo カード番号
     * @param paymentType 支払区分
     * @param storeUid 店舗UID
     * @param unionPayFlg 銀聯フラグ
     * @param commonSession 共通スキーマセッション
     * @return 加盟店番号
     * @throws PaymentException 決済サービス例外
     */
    private static AffCardSettingDetailEntity checkAffiliatedCard(String recvCoCode,
        String cardNo,
        String paymentType,
        Long storeUid,
        boolean unionPayFlg,
        Session commonSession) throws PaymentException {

        // 提携カードの問合せ
        AffiliatedCardDao affiliatedCardDao =
            new AffiliatedCardDao(commonSession);
        List<AffCardBinSettingEntity> affiliatedList =
            affiliatedCardDao.findAffiliatedCardByStoreId(storeUid, unionPayFlg);

        AffCardSettingDetailEntity affCardSettingDetailEntity = null;
        for (AffCardBinSettingEntity entity : affiliatedList) {
            // binレンジをカード番号の桁数で0パディング
            String binFrom =
                convertBinFormatFrom(cardNo.length(), entity.getBinRangeFrom());
            // binレンジをカード番号の桁数で9パディング
            String binTo =
                convertBinFormatTo(cardNo.length(), entity.getBinRangeTo());
            if (0 <= cardNo.compareTo(binFrom) && cardNo.compareTo(binTo) <= 0) {

                // 加盟店番号（提携）の問い合わせ
                AffCardSettingDetailDao affCardSettingDetailDao =
                    new AffCardSettingDetailDao(commonSession);
                affCardSettingDetailEntity =
                    affCardSettingDetailDao
                        .findAffCardSettingDetailByStoreId(storeUid,
                            entity.getAffiliatedCardEntity()
                                .getAffiliatedCardUid(),
                            recvCoCode,
                            Integer.parseInt(paymentType));
                // 提携カードBIN設定に存在し提携カード詳細が存在しない場合エラー
                if (affCardSettingDetailEntity == null) {
                    throw new PaymentException(
                        PaymentErrorCode.Credit.ERR_CMN_ALLIANCE_DECISION_FOR_REAL_AFFILIATE_NO_FOT_FOUND);
                }
                break;
            }
        }

        return affCardSettingDetailEntity;

    }

    /**
     * <p>
     * 提携カード加盟店番号取得.
     * </p>
     *
     * @param paymentType 支払区分
     * @param storeUid 店舗UID
     * @param creditCardCoEntity カード会社情報
     * @param unionPayFlg 銀聯フラグ
     * @param commonSession 共通スキーマセッション
     * @return 加盟店番号
     * @throws PaymentException 決済サービス例外
     */
    private static AffCardSettingDetailEntity checkAffiliatedCardByKid(
        String paymentType,
        Long storeUid,
        CreditCardCoEntity creditCardCoEntity,
        boolean unionPayFlg,
        Session commonSession) throws PaymentException {

        // 加盟店番号（提携）の問い合わせ
        AffCardSettingDetailDao affCardSettingDetailDao =
            new AffCardSettingDetailDao(commonSession);

        AffCardSettingDetailEntity affCardSettingDetailEntity =
            affCardSettingDetailDao.findAffCardSettingDetailByStoreIdByKid(
                storeUid,
                creditCardCoEntity.getCreditCardCoUid(),
                Integer.parseInt(paymentType));

        return affCardSettingDetailEntity;
    }

    /**
     * <p>
     * プロパー（非提携）カード加盟店番号取得.
     * </p>
     *
     * @param recvCoCode 加盟店契約会社コード
     * @param cardNo カード番号
     * @param paymentType 支払区分
     * @param storeUid 店舗UID
     * @param unionPayFlg 銀聯フラグ
     * @param commonSession 共通スキーマセッション
     * @param errMap エラーマップ
     * @return 加盟店番号
     * @throws PaymentException 決済サービス例外
     */
    private static String checkProperCard(String recvCoCode,
        String cardNo,
        String paymentType,
        Long storeUid,
        boolean unionPayFlg,
        Session commonSession) throws PaymentException {

        MemStoreContrDetailDao memStoreContrDetailDao =
            new MemStoreContrDetailDao(commonSession);
        MemStoreContrDetailEntity memStoreContrDetailEntity =
            memStoreContrDetailDao
                .findMemStoreContrDetailsByStoreUid(recvCoCode,
                    storeUid,
                    Long.parseLong(paymentType),
                    unionPayFlg);

        // 提携カードでないかつ加盟店契約詳細が存在しない場合エラー
        if (memStoreContrDetailEntity == null) {
            throw new PaymentException(PaymentErrorCode.Credit.ERR_CMN_ALLIANCE_DECISION_FOR_REAL_PROPER_NO_FOT_FOUND);
        }

        return memStoreContrDetailEntity.getMemberStoreNo();

    }

    /**
     * <p>
     * プロパー（非提携）カード加盟店番号取得.
     * </p>
     *
     * @param paymentType 支払区分
     * @param storeUid 店舗UID
     * @param unionPayFlg 銀聯フラグ
     * @param creditCardCoEntity カード会社情報
     * @param commonSession 共通スキーマセッション
     * @return 加盟店番号
     * @throws PaymentException 決済サービス例外
     */
    private static String checkProperCardByKid(
        String paymentType,
        Long storeUid,
        boolean unionPayFlg,
        CreditCardCoEntity creditCardCoEntity,
        Session commonSession) throws PaymentException {

        MemStoreContrDetailDao memStoreContrDetailDao =
            new MemStoreContrDetailDao(commonSession);
        MemStoreContrDetailEntity memStoreContrDetailEntity =
            memStoreContrDetailDao
                .findMemStoreContrDetailsByStoreUidByKid(
                    storeUid,
                    creditCardCoEntity.getCreditCardCoUid(),
                    Long.parseLong(paymentType),
                    unionPayFlg);

        // 提携カードでないかつ加盟店契約詳細が存在しない場合エラー
        if (memStoreContrDetailEntity == null) {
            throw new PaymentException(PaymentErrorCode.Credit.ERR_CMN_ALLIANCE_DECISION_FOR_REAL_PROPER_NO_FOT_FOUND);
        }

        return memStoreContrDetailEntity.getMemberStoreNo();

    }

    /**
     * <p>
     * BINレンジ判定用文字列編集. 右0パディングを行う。
     * </p>
     *
     * @param cardNoLen カード番号桁数
     * @param bin BIN-FROM
     * @return 編集後文字列
     */
    public static String convertBinFormatFrom(int cardNoLen, String bin) {
        if (bin.length() < cardNoLen) {
            return StringFormatter.rightPad(bin, cardNoLen, "0");
        } else {
            return bin;
        }
    }

    /**
     * <p>
     * BINレンジ判定用文字列編集. 右9パディングを行う。
     * </p>
     *
     * @param cardNoLen カード番号桁数
     * @param bin BIN-TO
     * @return 編集後文字列
     */
    public static String convertBinFormatTo(int cardNoLen, String bin) {
        if (bin.length() < cardNoLen) {
            return StringFormatter.rightPad(bin, cardNoLen, "9");
        } else {
            return bin;
        }
    }

    /**
     * <p>
     * 決済センター振り分け（API-G0102-01）.
     * </p>
     *
     * @author cC13611
     *
     * @param paymentMeans 決済手段
     * @param terminalId 端末識別番号
     * @param commonSession コモンセッション
     * @return 決済センター
     * @throws PaymentException 例外
     */
    public static String getSettlementCenter(String paymentMeans,
        String terminalId, Session commonSession) throws PaymentException {
        String res = null;
        // 必須チェック
        if (!PaymentValidators.NOT_EMPTY.validate(paymentMeans)) {
            throw new PaymentException(PaymentErrorCode.Credit.ERR_CMN_GET_SETTLEMENT_CENTER_PAYMENT_MEANS_EMPTY);
        }
        if (!PaymentValidators.NOT_EMPTY.validate(terminalId)) {
            throw new PaymentException(PaymentErrorCode.Credit.ERR_CMN_GET_SETTLEMENT_CENTER_TERMINALID_EMPTY);
        }
        if (commonSession == null) {
            throw new PaymentException();
        }
        try {
            // 決済センター（サービス事業者）の問合せと決済手段の利用判定
            TerminalDao terminalDao = new TerminalDao(commonSession);
            StoreDao storeDao = new StoreDao(commonSession);
            ClientCompanyDao clientCompanyDao = new ClientCompanyDao(commonSession);

            PaymentWay paymentWay = PaymentWay.fromCode(PaymentType.CREDIT,
                paymentMeans);

            // 端末の決済手段利用判定の問合せ
            Long sotreUid =
                terminalDao.findStoreUidByPaymentWayAndTerminalId(
                (long) paymentWay.getUid(), terminalId);

            // 0件の場合、エラー
            if (sotreUid == null) {
                throw new PaymentException(PaymentErrorCode.Credit.ERR_CMN_GET_TERMINAL_PAYMENT_WAY_NOT_UNIQUE);
            }

            // 店舗の決済手段利用判定の問合せ
            Long clientCompanyUid =
                storeDao.findClientCompanyUidByPaymentWayAndStoreUiId(
                    (long) paymentWay.getUid(), sotreUid);

            // 0件の場合、エラー
            if (clientCompanyUid == null) {
                throw new PaymentException(PaymentErrorCode.Credit.ERR_CMN_GET_STORE_PAYMENT_WAY_NOT_UNIQUE);
            }

            // サービス事業者の特定と契約企業の決済手段利用判定の問合せ
            Integer serviceProviderUid =
                clientCompanyDao.findProviderByPaymentWayAndClientCompanyUid(
                    (long) paymentWay.getUid(), clientCompanyUid);

            // 0件の場合、エラー
            if (serviceProviderUid == null) {
                throw new PaymentException(
                    PaymentErrorCode.Credit.ERR_CMN_GET_SETTLEMENT_CENTER_SERVICE_PROVIDER_NOT_UNIQUE);
            }
            res = ServiceProvider.fromUid(serviceProviderUid).getId();
        } catch (HibernateException he) {
            throw new PaymentException(PaymentErrorCode.Credit.ERR_CMN_GET_SETTLEMENT_CENTER_DB_ERROR,
                he);
        }

        return res;
    }

    /**
     * <p>
     * 通信ID取得.
     * </p>
     *
     * @param tenantSession テナントセッション
     * @return 通信ID
     */
    public static long generateCommId(Session tenantSession) {
        return SequenceAccessorUtils.getLongNextSequence(tenantSession,
            Sequence.SEQ_COMM_ID);
    }

    /**
     * クレジット対面の通信履歴の出力（端末-GW間[要求]）。
     *
     * @param paymentRequest 決済共通リクエスト情報
     * @param commId 通信ID
     * @param clientCompanyUid 契約企業UID
     * @param dptSelectItemName1 所属選択肢名1
     * @param dptSelectItemName2 所属選択肢名2
     * @param storeSelectItemName1 店舗選択肢名1
     * @param storeSelectItemName2 店舗選択肢名2
     * @param terminalSelectItemName1 端末選択肢名1
     * @param terminalSelectItemName2 端末選択肢名2
     * @param isPaymentLinkUse 決済連動利用フラグ
     * @param terminalEntity 端末
     * @param storeEntity 店舗
     * @param departmentEntity 所属
     * @param userEntity ユーザー
     * @param tenantSession テナントセッション
     * @return 共通リクエスト通信履歴
     */
    public static CommonRequestHistoryEntity insertRequestHistoryReal(PaymentRequest paymentRequest,
        long commId,
        long clientCompanyUid,
        String dptSelectItemName1,
        String dptSelectItemName2,
        String storeSelectItemName1,
        String storeSelectItemName2,
        String terminalSelectItemName1,
        String terminalSelectItemName2,
        boolean isPaymentLinkUse,
        TerminalEntity terminalEntity,
        StoreEntity storeEntity,
        DepartmentEntity departmentEntity,
        UserEntity userEntity,
        Session tenantSession) {

        Transaction transaction = null;
        try {
            // トランザクションの開始
            transaction = tenantSession.beginTransaction();

            // 共通リクエスト通信履歴登録
            CommonRequestHistoryEntity commonRequestHistoryEntity =
                insertCommonRequestHistoryReal(paymentRequest,
                    commId,
                    clientCompanyUid,
                    dptSelectItemName1,
                    dptSelectItemName2,
                    storeSelectItemName1,
                    storeSelectItemName2,
                    terminalSelectItemName1,
                    terminalSelectItemName2,
                    isPaymentLinkUse,
                    terminalEntity,
                    storeEntity,
                    departmentEntity,
                    userEntity,
                    tenantSession);

            // クレジット通信履歴(リクエスト)登録
            insertCreditCommHisReqReal(paymentRequest,
                commonRequestHistoryEntity,
                userEntity,
                tenantSession);

            transaction.commit();

            return commonRequestHistoryEntity;
        } finally {
            if (transaction != null) {
                if (transaction.isActive()) {
                    transaction.rollback();
                }
            }
        }
    }

    /**
     * <p>
     * 対面の共通リクエスト通信履歴テーブル登録。
     * </p>
     *
     * @param paymentRequest 決済共通リクエスト
     * @param commId 通信ID
     * @param clientCompanyUid 契約企業UID
     * @param dptSelectItemName1 所属選択肢名1
     * @param dptSelectItemName2 所属選択肢名2
     * @param storeSelectItemName1 店舗選択肢名1
     * @param storeSelectItemName2 店舗選択肢名2
     * @param terminalSelectItemName1 端末選択肢名1
     * @param terminalSelectItemName2 端末選択肢名2
     * @param isPaymentLinkUse 決済連動利用フラグ
     * @param terminalEntity 端末
     * @param storeEntity 店舗
     * @param departmentEntity 所属
     * @param userEntity ユーザー
     * @param tenantSession テナントセッション
     * @return 共通リクエスト通信履歴
     */
    private static CommonRequestHistoryEntity insertCommonRequestHistoryReal(PaymentRequest paymentRequest,
        long commId,
        long clientCompanyUid,
        String dptSelectItemName1,
        String dptSelectItemName2,
        String storeSelectItemName1,
        String storeSelectItemName2,
        String terminalSelectItemName1,
        String terminalSelectItemName2,
        boolean isPaymentLinkUse,
        TerminalEntity terminalEntity,
        StoreEntity storeEntity,
        DepartmentEntity departmentEntity,
        UserEntity userEntity,
        Session tenantSession) {

        // 共通リクエスト通信履歴
        CommonRequestHistoryDao commonHistoryRequestDao =
            new CommonRequestHistoryDao(tenantSession);
        CommonRequestHistoryEntity commonRequestHistoryEntity =
            new CommonRequestHistoryEntity();

        // （SYS）登録ユーザ
        commonRequestHistoryEntity.setRegisterUserEntity(userEntity);

        // （SYS）登録日時
        commonRequestHistoryEntity.setRegisteredDate(
            DateUtility.convertYYYYMMDDHHMMSSToDate(
                paymentRequest.getValue(PaymentRequest.Keys.Secret.RECEPTION_DATE)));

        // POSレシート番号
        commonRequestHistoryEntity.setPosReceiptNo(
            DBUtility.getSafeStringOfNull(paymentRequest.getValue(PaymentRequest.Keys.Credit.POSRECEIPTNO),
                PaymentValidators.Credit2.POSRECEIPTNO));

        String cardNo = paymentRequest.getValue(PaymentRequest.Keys.Credit.PAN);
        String cardNoEncryption = null;
        String cardNo4digits = null;

        if (StringUtils.isNotEmpty(cardNo)) {
            // カード番号（暗号化）
            EncryptUtility encryptUtility =
                new EncryptUtility(tenantSession, clientCompanyUid);
            cardNoEncryption = encryptUtility.encryptPan(cardNo);

            // カード番号（下4桁）
            if (4 <= cardNo.length()) {
                cardNo4digits = CardNoUtility.getLast4digits(cardNo);
            }
        }

        // カード番号（暗号化）
        commonRequestHistoryEntity.setCardNoEncryption(cardNoEncryption);

        // カード番号（下4桁）
        commonRequestHistoryEntity.setCardNo4digits(cardNo4digits);

        // 決済連動用ユニーク番号
        if (isPaymentLinkUse) {
            commonRequestHistoryEntity.setPayLinkUniqueNo(DBUtility.getSafeStringOfNull(
                paymentRequest.getValue(PaymentRequest.Keys.Credit.SETTLEMENTINTERLOCKINGUNIQUENO),
                PaymentValidators.Credit2.SETTLEMENTINTERLOCKINGUNIQUENO));
        }

        // 取引金額
        Integer amount =
            DBUtility.getSafeIntegerOfNull(paymentRequest.getValue(PaymentRequest.Keys.Credit.AMOUNT),
                PaymentValidators.Credit2.AMOUNT);
        commonRequestHistoryEntity.setRequestDealAmount(amount);

        // 対面フラグ
        commonRequestHistoryEntity.setRealStoreFlg(true);

        // 端末識別番号(TID)
        commonRequestHistoryEntity.setTerminalIdNoTid(
            DBUtility.getSafeStringOfNull(paymentRequest.getValue(PaymentRequest.Keys.Credit.TERMINALID),
                PaymentValidators.Credit2.TERMINALID));

        // 端末送信時刻
        commonRequestHistoryEntity.setTerminalSendDate(
            DBUtility.getSafeDateOfNull(paymentRequest.getValue(PaymentRequest.Keys.Credit.TRADEDATE),
                PaymentValidators.Credit2.TRADEDATE,
                DBUtility.TIMESTAMP_YYYYMMDDHHMMSS));

        // 通信ID
        commonRequestHistoryEntity.setCommId(commId);

        // 伝票番号
        commonRequestHistoryEntity.setPaymentNo(
            DBUtility.getSafeStringOfNull(paymentRequest.getValue(PaymentRequest.Keys.Credit.SALENUM),
                PaymentValidators.Credit2.SALENUM_WEB));

        //所属ID
        commonRequestHistoryEntity.setDepartmentId(departmentEntity.getDepartmentId());
        //店舗ID
        commonRequestHistoryEntity.setStoreId(storeEntity.getStoreId());
        //端末ID
        commonRequestHistoryEntity.setTerminalId(terminalEntity.getTerminalId());
        // 端末UID
        commonRequestHistoryEntity.setTerminalEntity(terminalEntity);

        // 決済種別UID
        PaymentType paymentType =
            PaymentType.fromCode(paymentRequest.getHeader().getPaymentType());
        Integer paymentTypeUid = paymentType.getUid();
        commonRequestHistoryEntity.setPaymentTypeUid(paymentTypeUid);

        // 決済手段UID
        PaymentWay paymentWay =
            PaymentWay.fromCode(paymentType, paymentRequest.getHeader()
                .getPaymentMeans());
        Integer paymentWayUid = paymentWay.getUid();
        commonRequestHistoryEntity.setPaymentWayUid(paymentWayUid);

        // 操作種別UID
        Integer operateTypeUid = OperateType.fromCode(paymentType,
            paymentRequest.getHeader().getOperationType()).getUid();
        commonRequestHistoryEntity.setOperateTypeUid(operateTypeUid);

        // 所属選択肢名1
        commonRequestHistoryEntity.setDptSelectItemName1(dptSelectItemName1);
        // 所属選択肢名2
        commonRequestHistoryEntity.setDptSelectItemName2(dptSelectItemName2);
        // 店舗選択肢名1
        commonRequestHistoryEntity.setStoreSelectItemName1(storeSelectItemName1);
        // 店舗選択肢名2
        commonRequestHistoryEntity.setStoreSelectItemName2(storeSelectItemName2);
        // 端末選択肢名1
        commonRequestHistoryEntity.setTerminalSelectItemName1(terminalSelectItemName1);
        // 端末選択肢名2
        commonRequestHistoryEntity.setTerminalSelectItemName2(terminalSelectItemName2);

        // 共通リクエスト通信履歴テーブル登録
        commonHistoryRequestDao.insert(commonRequestHistoryEntity);

        return commonRequestHistoryEntity;
    }

    /**
     * <p>
     * 対面のクレジット通信履歴テーブル登録。
     * </p>
     *
     * @param paymentRequest 決済共通リクエスト情報
     * @param commonRequestHistoryEntity 共通リクエスト通信履歴
     * @param userEntity ユーザー
     * @param tenantSession テナントセッション
     */
    private static void insertCreditCommHisReqReal(PaymentRequest paymentRequest,
        CommonRequestHistoryEntity commonRequestHistoryEntity,
        UserEntity userEntity,
        Session tenantSession) {

        // クレジット通信履歴(リクエスト)の挿入
        CreditCommHisReqDao creditCommHisReqDao =
            new CreditCommHisReqDao(tenantSession);
        CreditCommHisReqEntity creditCommHisReqEntity =
            new CreditCommHisReqEntity();

        // 操作種別UID
        String operationTypeCode = StringUtils.defaultString(paymentRequest.getHeader()
            .getOperationType());
        OperateType operateType = OperateType.fromCode(PaymentType.CREDIT, operationTypeCode);

        // （SYS）登録ユーザ
        creditCommHisReqEntity.setRegisterUserEntity(userEntity);

        // （SYS）登録日時
        creditCommHisReqEntity.setRegisteredDate(DateUtility.getCurrentDate());

        // POS番号
        creditCommHisReqEntity.setPosNo(null);

        // オプション1
        creditCommHisReqEntity.setOption1(
            DBUtility.getSafeStringOfNull(paymentRequest.getValue(PaymentRequest.Keys.Credit.OPTION1),
                PaymentValidators.Credit2.OPTION1));

        // オプション2
        creditCommHisReqEntity.setOption2(
            DBUtility.getSafeStringOfNull(paymentRequest.getValue(PaymentRequest.Keys.Credit.OPTION2),
                PaymentValidators.Credit2.OPTION2));

        // オプション3
        creditCommHisReqEntity.setOption3(
            DBUtility.getSafeStringOfNull(paymentRequest.getValue(PaymentRequest.Keys.Credit.OPTION3),
                PaymentValidators.Credit2.OPTION3));

        // 商品コード
        creditCommHisReqEntity.setItemCd(
            DBUtility.getSafeStringOfNull(paymentRequest.getValue(PaymentRequest.Keys.Credit.GOODS),
                PaymentValidators.Credit2.GOODS));

        // 有効期限（月）と（年）
        String expirationDate =
            DBUtility.getSafeStringOfNull(paymentRequest.getValue(PaymentRequest.Keys.Credit.EXPIRATIONDATE),
                PaymentValidators.Credit2.EXPIRATIONDATE);
        if (PaymentValidators.NOT_EMPTY.validate(expirationDate)) {
            // 有効期限（月）
            creditCommHisReqEntity.setExpirationDateMonth(Integer.parseInt(expirationDate.substring(2, 4)));
            // 有効期限（年）
            creditCommHisReqEntity.setExpirationDateYear(Integer.parseInt(expirationDate.substring(0, 2)));
        }

        // 端末処理通番
        creditCommHisReqEntity.setTerminalSerialNo(DBUtility.getSafeStringOfNull(
            paymentRequest.getValue(PaymentRequest.Keys.Credit.TERMPROCNO),
            PaymentValidators.Credit2.TERMPROCNO));

        // KID
        if (OperateType.CREDIT_AUTHORI_IC_AUTH_REQUEST == operateType
            || OperateType.CREDIT_CAPTURE == operateType
            || OperateType.CREDIT_CAPTURE_RETURN == operateType
            || OperateType.CREDIT_APPROVE_CAPTURE == operateType) {
            creditCommHisReqEntity.setKid(
                DBUtility.getSafeStringOfNull(paymentRequest.getValue(PaymentRequest.Keys.Credit.KID),
                PaymentValidators.Credit2.KID));
        }

        // 現地取引日時
        creditCommHisReqEntity.setLocalDealDate(
            DateUtility.convertYYYYMMDDHHMMSSToDate(paymentRequest.getValue(PaymentRequest.Keys.Credit.LOCALDEALDATE)));

        // 共通リクエスト通信履歴UID
        creditCommHisReqEntity.setCommonRequestHistoryEntity(commonRequestHistoryEntity);

        // クレジット通信履歴(リクエスト)テーブル登録
        creditCommHisReqDao.insert(creditCommHisReqEntity);
    }

    /**
     * クレジット非対面の通信履歴の出力（端末-GW間[要求]）。
     *
     * @param paymentRequest 決済共通リクエスト情報
     * @param commId 通信ID
     * @param clientCompanyUid 契約企業UID
     * @param editCardNo ハイフン削除済カード番号
     * @param dptSelectItemName1 所属選択肢名1
     * @param dptSelectItemName2 所属選択肢名2
     * @param storeSelectItemName1 店舗選択肢名1
     * @param storeSelectItemName2 店舗選択肢名2
     * @param terminalSelectItemName1 端末選択肢名1
     * @param terminalSelectItemName2 端末選択肢名2
     * @param isPaymentLinkUse 決済連動利用フラグ
     * @param terminalEntity 端末
     * @param storeEntity 店舗
     * @param departmentEntity 所属
     * @param userEntity ユーザー
     * @param tenantSession テナントセッション
     * @return 共通リクエスト通信履歴
     */
    public static CommonRequestHistoryEntity insertRequestHistoryWeb(PaymentRequest paymentRequest,
        long commId,
        long clientCompanyUid,
        String editCardNo,
        String dptSelectItemName1,
        String dptSelectItemName2,
        String storeSelectItemName1,
        String storeSelectItemName2,
        String terminalSelectItemName1,
        String terminalSelectItemName2,
        boolean isPaymentLinkUse,
        TerminalEntity terminalEntity,
        StoreEntity storeEntity,
        DepartmentEntity departmentEntity,
        UserEntity userEntity,
        Session tenantSession) {

        Transaction transaction = null;
        try {
            // トランザクションの開始
            transaction = tenantSession.beginTransaction();

            // 共通リクエスト通信履歴登録
            CommonRequestHistoryEntity commonRequestHistoryEntity =
                insertCommonRequestHistoryWeb(paymentRequest,
                    commId,
                    clientCompanyUid,
                    editCardNo,
                    dptSelectItemName1,
                    dptSelectItemName2,
                    storeSelectItemName1,
                    storeSelectItemName2,
                    terminalSelectItemName1,
                    terminalSelectItemName2,
                    isPaymentLinkUse,
                    terminalEntity,
                    storeEntity,
                    departmentEntity,
                    userEntity,
                    tenantSession);

            // クレジット通信履歴(リクエスト)登録
            insertCreditCommHisReqWeb(paymentRequest,
                commonRequestHistoryEntity,
                userEntity,
                tenantSession);

            transaction.commit();

            return commonRequestHistoryEntity;
        } finally {
            if (transaction != null) {
                if (transaction.isActive()) {
                    transaction.rollback();
                }
            }
        }

    }

    /**
     * <p>
     * 非対面の共通リクエスト通信履歴テーブル登録。
     * </p>
     *
     * @param paymentRequest 決済共通リクエスト
     * @param commId 通信ID
     * @param clientCompanyUid 契約企業UID
     * @param editCardNo ハイフン削除済カード番号
     * @param dptSelectItemName1 所属選択肢名1
     * @param dptSelectItemName2 所属選択肢名2
     * @param storeSelectItemName1 店舗選択肢名1
     * @param storeSelectItemName2 店舗選択肢名2
     * @param terminalSelectItemName1 端末選択肢名1
     * @param terminalSelectItemName2 端末選択肢名2
     * @param isPaymentLinkUse 決済連動利用フラグ
     * @param terminalEntity 端末
     * @param storeEntity 店舗
     * @param departmentEntity 所属
     * @param userEntity ユーザー
     * @param tenantSession テナントセッション
     * @return 共通リクエスト通信履歴
     */
    private static CommonRequestHistoryEntity insertCommonRequestHistoryWeb(PaymentRequest paymentRequest,
        long commId,
        long clientCompanyUid,
        String editCardNo,
        String dptSelectItemName1,
        String dptSelectItemName2,
        String storeSelectItemName1,
        String storeSelectItemName2,
        String terminalSelectItemName1,
        String terminalSelectItemName2,
        boolean isPaymentLinkUse,
        TerminalEntity terminalEntity,
        StoreEntity storeEntity,
        DepartmentEntity departmentEntity,
        UserEntity userEntity,
        Session tenantSession) {

        // 共通リクエスト通信履歴
        CommonRequestHistoryDao commonHistoryRequestDao =
            new CommonRequestHistoryDao(tenantSession);
        CommonRequestHistoryEntity commonRequestHistoryEntity =
            new CommonRequestHistoryEntity();

        // （SYS）登録ユーザ
        commonRequestHistoryEntity.setRegisterUserEntity(userEntity);

        // （SYS）登録日時
        commonRequestHistoryEntity.setRegisteredDate(
            DateUtility.convertYYYYMMDDHHMMSSToDate(
                paymentRequest.getValue(PaymentRequest.Keys.Secret.RECEPTION_DATE)));

        // POSレシート番号
        commonRequestHistoryEntity.setPosReceiptNo(
            DBUtility.getSafeStringOfNull(paymentRequest.getValue(PaymentRequest.Keys.Credit.POSRECEIPTNO),
                PaymentValidators.Credit2.POSRECEIPTNO));

        String cardNoEncryption = null;
        String cardNo4digits = null;

        // カード番号
        if (PaymentValidators.NOT_EMPTY.validate(editCardNo)) {
            // カード番号（暗号化）
            EncryptUtility encryptUtility =
                new EncryptUtility(tenantSession, clientCompanyUid);
            cardNoEncryption = encryptUtility.encryptPan(editCardNo);

            // カード番号（下4桁）
            if (4 <= editCardNo.length()) {
                cardNo4digits = CardNoUtility.getLast4digits(editCardNo);
            }
        }

        // カード番号（暗号化）
        commonRequestHistoryEntity.setCardNoEncryption(cardNoEncryption);
        // カード番号（下4桁）
        commonRequestHistoryEntity.setCardNo4digits(cardNo4digits);

        // 決済連動用ユニーク番号
        if (isPaymentLinkUse) {
            commonRequestHistoryEntity.setPayLinkUniqueNo(DBUtility.getSafeStringOfNull(
                paymentRequest.getValue(PaymentRequest.Keys.Credit.SETTLEMENTINTERLOCKINGUNIQUENO),
                PaymentValidators.Credit2.SETTLEMENTINTERLOCKINGUNIQUENO));
        }

        // 取引金額
        Integer amount =
            DBUtility.getSafeIntegerOfNull(paymentRequest.getValue(PaymentRequest.Keys.Credit.AMOUNT),
                PaymentValidators.Credit2.AMOUNT);
        commonRequestHistoryEntity.setRequestDealAmount(amount);

        // 対面フラグ
        commonRequestHistoryEntity.setRealStoreFlg(false);

        // 店舗ID
        commonRequestHistoryEntity.setTerminalIdNoTid(
            DBUtility.getSafeStringOfNull(paymentRequest.getValue(PaymentRequest.Keys.Credit.SHOPID),
                PaymentValidators.Credit2.SHOPID));

        // 端末送信時刻
        commonRequestHistoryEntity.setTerminalSendDate(
            DBUtility.getSafeDateOfNull(paymentRequest.getValue(PaymentRequest.Keys.Credit.TRADEDATE),
                PaymentValidators.Credit2.TRADEDATE,
                DBUtility.TIMESTAMP_YYYYMMDDHHMMSS));

        // 通信ID
        commonRequestHistoryEntity.setCommId(commId);

        // 伝票番号
        commonRequestHistoryEntity.setPaymentNo(
            DBUtility.getSafeStringOfNull(paymentRequest.getValue(PaymentRequest.Keys.Credit.SALENUM),
                PaymentValidators.Credit2.SALENUM_WEB));

        //所属ID
        commonRequestHistoryEntity.setDepartmentId(departmentEntity.getDepartmentId());

        //店舗ID
        commonRequestHistoryEntity.setStoreId(storeEntity.getStoreId());

        //端末ID
        commonRequestHistoryEntity.setTerminalId(terminalEntity.getTerminalId());

        // 端末UID
        commonRequestHistoryEntity.setTerminalEntity(terminalEntity);

        // 決済種別UID
        PaymentType paymentType =
            PaymentType.fromCode(paymentRequest.getHeader().getPaymentType());
        Integer paymentTypeUid = paymentType.getUid();
        commonRequestHistoryEntity.setPaymentTypeUid(paymentTypeUid);

        // 決済手段UID
        PaymentWay paymentWay =
            PaymentWay.fromCode(paymentType, paymentRequest.getHeader()
                .getPaymentMeans());
        Integer paymentWayUid = paymentWay.getUid();
        commonRequestHistoryEntity.setPaymentWayUid(paymentWayUid);

        // 操作種別UID
        int operateTypeUid = OperateType.fromCode(paymentType,
            paymentRequest.getHeader().getOperationType()).getUid();
        // Web与信の場合
        if (OperateType.CREDIT_WEB_AUTH.getUid() == operateTypeUid) {
            operateTypeUid = getOperationType(paymentRequest);
        }
        commonRequestHistoryEntity.setOperateTypeUid(operateTypeUid);

        // 所属選択肢名1
        commonRequestHistoryEntity.setDptSelectItemName1(dptSelectItemName1);
        // 所属選択肢名2
        commonRequestHistoryEntity.setDptSelectItemName2(dptSelectItemName2);
        // 店舗選択肢名1
        commonRequestHistoryEntity.setStoreSelectItemName1(storeSelectItemName1);
        // 店舗選択肢名2
        commonRequestHistoryEntity.setStoreSelectItemName2(storeSelectItemName2);
        // 端末選択肢名1
        commonRequestHistoryEntity.setTerminalSelectItemName1(terminalSelectItemName1);
        // 端末選択肢名2
        commonRequestHistoryEntity.setTerminalSelectItemName2(terminalSelectItemName2);

        // 共通リクエスト通信履歴テーブル登録
        commonHistoryRequestDao.insert(commonRequestHistoryEntity);

        return commonRequestHistoryEntity;
    }

    /**<p>Web与信の場合、売上予約日を元に操作種別を特定する。</p>
     *
     * @param paymentRequest 決済共通リクエスト
     * @return 操作種別
     */
    private static int getOperationType(PaymentRequest paymentRequest) {
        Date reservedSalesDate = null;
        String reservedSalesDateVal = paymentRequest.getValue(PaymentRequest.Keys.Credit.RESERVEDSALESDATE);
        if (PaymentValidators.NOT_EMPTY.validate(reservedSalesDateVal)) {
            // <決済共通リクエスト.売上予約日>の属性・桁数チェック
            if (PaymentValidators.Credit2.RESERVEDSALESDATE.validateLength(reservedSalesDateVal)
                && PaymentValidators.Credit2.RESERVEDSALESDATE.validateFormat(reservedSalesDateVal)) {
                reservedSalesDate = DateUtility.convertYYYYMMDDToDate(reservedSalesDateVal);
            }
        }

        Date now = DateUtility.convertYYYYMMDDToDate(DateUtility.formatYYYYMMDD(DateUtility.getCurrentDate()));

        // 売上予約日が存在しない場合は与信とする
        if (reservedSalesDate == null) {
            return OperateType.CREDIT_WEB_AUTH.getUid();
        }

        if (reservedSalesDate.compareTo(now) == 0) {
            // 売上予約日が処理日の場合：与信即時売上
            return OperateType.CREDIT_WEB_AUTH_CAPTURE.getUid();
        } else if (reservedSalesDate.compareTo(now) < 0) {
            // 売上予約日が処理日より前の場合：与信
            return OperateType.CREDIT_WEB_AUTH.getUid();
        } else {
            // 売上予約日が処理日より後の場合：与信後売上予約
            return OperateType.CREDIT_WEB_AUTH_CAPTURE_RESERVE.getUid();
        }
    }

    /**
     * <p>
     * 非対面のクレジット通信履歴テーブル登録。
     * </p>
     *
     * @param paymentRequest 決済共通リクエスト情報
     * @param commonRequestHistoryEntity 共通リクエスト通信履歴
     * @param userEntity ユーザー
     * @param tenantSession テナントセッション
     */
    private static void insertCreditCommHisReqWeb(PaymentRequest paymentRequest,
        CommonRequestHistoryEntity commonRequestHistoryEntity,
        UserEntity userEntity,
        Session tenantSession) {

        // クレジット通信履歴(リクエスト)の挿入
        CreditCommHisReqDao creditCommHisReqDao =
            new CreditCommHisReqDao(tenantSession);
        CreditCommHisReqEntity creditCommHisReqEntity =
            new CreditCommHisReqEntity();

        // （SYS）登録ユーザ
        creditCommHisReqEntity.setRegisterUserEntity(userEntity);

        // （SYS）登録日時
        creditCommHisReqEntity.setRegisteredDate(DateUtility.getCurrentDate());

        // POS番号
        creditCommHisReqEntity.setPosNo(
            DBUtility.getSafeStringOfNull(paymentRequest.getValue(PaymentRequest.Keys.Credit.POSNO),
                PaymentValidators.Credit2.POSNO));

        // オプション1
        creditCommHisReqEntity.setOption1(
            DBUtility.getSafeStringOfNull(paymentRequest.getValue(PaymentRequest.Keys.Credit.OPTION1),
                PaymentValidators.Credit2.OPTION1));

        // オプション2
        creditCommHisReqEntity.setOption2(
            DBUtility.getSafeStringOfNull(paymentRequest.getValue(PaymentRequest.Keys.Credit.OPTION2),
                PaymentValidators.Credit2.OPTION2));

        // オプション3
        creditCommHisReqEntity.setOption3(
            DBUtility.getSafeStringOfNull(paymentRequest.getValue(PaymentRequest.Keys.Credit.OPTION3),
                PaymentValidators.Credit2.OPTION3));

        // 商品コード
        creditCommHisReqEntity.setItemCd(
            DBUtility.getSafeStringOfNull(paymentRequest.getValue(PaymentRequest.Keys.Credit.GOODS),
                PaymentValidators.Credit2.GOODS));

        // 有効期限（月）
        creditCommHisReqEntity.setExpirationDateMonth(
            DBUtility.getSafeIntegerOfNull(paymentRequest.getValue(PaymentRequest.Keys.Credit.CARDEXPIRY1),
                PaymentValidators.Credit2.CARDEXPIRY1));

        // 有効期限（年）
        creditCommHisReqEntity.setExpirationDateYear(
            DBUtility.getSafeIntegerOfNull(paymentRequest.getValue(PaymentRequest.Keys.Credit.CARDEXPIRY2),
                PaymentValidators.Credit2.CARDEXPIRY2));

        // 共通リクエスト通信履歴UID
        creditCommHisReqEntity.setCommonRequestHistoryEntity(commonRequestHistoryEntity);

        // クレジット通信履歴(リクエスト)テーブル登録
        creditCommHisReqDao.insert(creditCommHisReqEntity);
    }

    /**
     * 対面の通信履歴の出力（端末-GW間[応答]）。
     *
     * @param paymentRequest 決済共通リクエスト情報,
     * @param paymentResponse 決済共通レスポンス情報
     * @param commId 通信ID
     * @param realDealHistoryUid 対面取引履歴UID
     * @param orgRealDealHistoryEntity 元対面取引履歴
     * @param authoryAdviceRealDealHistoryEntity オーソリアドバイスの対面取引履歴
     * @param userEntity ユーザー
     * @param commonRequestHistoryEntity 共通リクエスト通信履歴
     * @param tenantSession テナントセッション
     *
     */
    public static void insertResponseHistoryReal(
        PaymentRequest paymentRequest,
        PaymentResponse paymentResponse,
        long commId,
        Long realDealHistoryUid,
        RealDealHistoryEntity orgRealDealHistoryEntity,
        RealDealHistoryEntity authoryAdviceRealDealHistoryEntity,
        UserEntity userEntity,
        CommonRequestHistoryEntity commonRequestHistoryEntity,
        Session tenantSession) {

        if (commonRequestHistoryEntity == null) {
            return;
        }

        Transaction transaction = null;
        try {
            // トランザクションの開始
            transaction = tenantSession.beginTransaction();

            // 更新した取引情報の取得
            RealDealHistoryEntity realDealHistoryEntity = null;

            if (realDealHistoryUid != null) {
                RealDealHistoryDao realDealHistoryDao = new RealDealHistoryDao(tenantSession);
                realDealHistoryEntity =
                    realDealHistoryDao.get(RealDealHistoryEntity.class, realDealHistoryUid);
            }

            // 共通レスポンス通信履歴テーブル登録
            CommonResponseHisEntity commonResponseHisEntity =
                insertCommonResponseHisReal(paymentRequest,
                    paymentResponse,
                    commId,
                    realDealHistoryEntity,
                    orgRealDealHistoryEntity,
                    authoryAdviceRealDealHistoryEntity,
                    userEntity,
                    commonRequestHistoryEntity,
                    tenantSession);

            // クレジット通信履歴(レスポンス)登録
            insertCreditCommHisResReal(paymentResponse,
                realDealHistoryEntity,
                userEntity,
                commonResponseHisEntity,
                tenantSession);

            // 共通リクエスト通信履歴カード番号（暗号化）更新
            if (realDealHistoryEntity != null) {
                updateCommonRequestHistoryCardNo(
                    commonRequestHistoryEntity.getCommonRequestHistoryUid(),
                    realDealHistoryEntity.getCardNoEncryption(),
                    tenantSession);
            }

            transaction.commit();

        } finally {
            if (transaction != null) {
                if (transaction.isActive()) {
                    transaction.rollback();
                }
            }
        }
    }

    /**
     * <p>
     * 対面の共通レスポンス通信履歴テーブル登録。
     * </p>
     *
     * @param paymentRequest 決済共通リクエスト情報
     * @param paymentResponse 決済共通レスポンス情報
     * @param commId 通信ID
     * @param realDealHistoryEntity 対面取引履歴
     * @param orgRealDealHistoryEntity 元対面取引履歴
     * @param authoryAdviceRealDealHistoryEntity オーソリアドバイスの対面取引履歴
     * @param userEntity ユーザー
     * @param commonRequestHistoryEntity 共通リクエスト通信履歴
     * @param tenantSession テナントセッション
     */
    private static CommonResponseHisEntity insertCommonResponseHisReal(
        PaymentRequest paymentRequest,
        PaymentResponse paymentResponse,
        long commId,
        RealDealHistoryEntity realDealHistoryEntity,
        RealDealHistoryEntity orgRealDealHistoryEntity,
        RealDealHistoryEntity authoryAdviceRealDealHistoryEntity,
        UserEntity userEntity,
        CommonRequestHistoryEntity commonRequestHistoryEntity,
        Session tenantSession) {

        CommonResponseHistoryDao commonHistoryResponseDao =
            new CommonResponseHistoryDao(tenantSession);
        CommonResponseHisEntity commonResponseHisEntity =
            new CommonResponseHisEntity();

        // 操作種別コードを取得
        String operationTypeCode = StringUtils.defaultString(paymentRequest.getHeader()
            .getOperationType());
        OperateType operateType = OperateType.fromCode(PaymentType.CREDIT, operationTypeCode);

        // （SYS）登録ユーザ
        commonResponseHisEntity.setRegisterUserEntity(userEntity);

        // （SYS）登録日時
        commonResponseHisEntity.setRegisteredDate(DateUtility.getCurrentDate());

        // 通信ID
        commonResponseHisEntity.setCommId(commId);

        // センタ処理時刻
        commonResponseHisEntity.setCenterProcessDate(
            DateUtility.convertYYYYMMDDHHMMSSToDate(
                paymentResponse.getValue(PaymentResponse.Keys.Credit.CENTERPROCTIME)));

        // 結果コード
        String resultCd = null;

        // 結果種別
        boolean resultType = false;

        // 共通リクエスト通信履歴
        commonResponseHisEntity.setCommonRequestHistoryEntity(commonRequestHistoryEntity);

        resultCd =
            paymentResponse.getValue(PaymentResponse.Keys.Credit.IDENTIFICATIONCODE);

        if (PaymentErrorCode.SUCCESS.equals(resultCd)) {
            resultType = true;

            // 確定カード番号（暗号化）
            // 確定カード番号（下4桁）
            // 確定カード番号マスク
            if (realDealHistoryEntity != null) {
                commonResponseHisEntity.setFixedDealCardNoEncrypt(realDealHistoryEntity.getCardNoEncryption());
                commonResponseHisEntity.setFixedCardNoLast4digits(realDealHistoryEntity.getCardNoLast4digits());
                commonResponseHisEntity.setFixedCardNoMask(realDealHistoryEntity.getCardNoMask());
            }
            if (NORMAL_DEAL.contains(operateType) || AMOUNT_CHANGE.contains(operateType)) {
                // 確定取引金額
                if (realDealHistoryEntity != null) {
                    commonResponseHisEntity.setFixedDealAmount(realDealHistoryEntity.getDealAmountResponse());
                }
            }
            if (OperateType.CREDIT_CAPTURE_RETURN == operateType) {
                // 元取引操作種別
                commonResponseHisEntity.setOriginalOperateTypeUid(OperateType.CREDIT_CAPTURE.getUid());
                // 元取引カード番号マスク
                commonResponseHisEntity.setOriginalDealCardNoMask(CardNoUtility.maskWithoutFirst6Last4(
                    DBUtility.getSafeStringOfNull(paymentRequest.getValue(PaymentRequest.Keys.Credit.PAN),
                        PaymentValidators.Credit2.PAN_REAL)));
                // 元取引金額
                commonResponseHisEntity.setOriginalDealAmount(commonRequestHistoryEntity.getRequestDealAmount());
            } else if (OperateType.CREDIT_REQUEST_CANCEL == operateType
                && orgRealDealHistoryEntity != null
                && OperateType.CREDIT_AUTHORI_IC_AUTH_REQUEST
                    == OperateType.fromCode(
                        PaymentType.CREDIT, orgRealDealHistoryEntity.getOperateTypeUid().toString())
                && authoryAdviceRealDealHistoryEntity != null) {
                // 元取引操作種別
                commonResponseHisEntity.setOriginalOperateTypeUid(
                    authoryAdviceRealDealHistoryEntity.getOperateTypeUid());
                if (orgRealDealHistoryEntity != null) {
                    // 元取引カード番号マスク
                    commonResponseHisEntity.setOriginalDealCardNoMask(orgRealDealHistoryEntity.getCardNoMask());
                    // 元取引金額
                    commonResponseHisEntity.setOriginalDealAmount(orgRealDealHistoryEntity.getDealAmountResponse());
                }
            } else if (DEAL_CANCEL.contains(operateType) || AMOUNT_CHANGE.contains(operateType)) {
                if (orgRealDealHistoryEntity != null) {
                    // 元取引操作種別
                    commonResponseHisEntity.setOriginalOperateTypeUid(orgRealDealHistoryEntity.getOperateTypeUid());
                    // 元取引カード番号マスク
                    commonResponseHisEntity.setOriginalDealCardNoMask(orgRealDealHistoryEntity.getCardNoMask());
                    // 元取引金額
                    commonResponseHisEntity.setOriginalDealAmount(orgRealDealHistoryEntity.getDealAmountResponse());
                }
            }
        }


        // 結果コード
        commonResponseHisEntity.setResultCd(resultCd);

        // 結果種別
        commonResponseHisEntity.setResultType(resultType);

        // 対面取引履歴
        commonResponseHisEntity.setRealDealHistoryEntity(realDealHistoryEntity);

        // 非対面取引履歴
        commonResponseHisEntity.setWebDealHistoryEntity(null);

        // 確定ポイント数１
        commonResponseHisEntity.setFixedPoint1(null);

        // 確定ポイント数２
        commonResponseHisEntity.setFixedPoint2(null);

        // 元取引ポイント数１
        commonResponseHisEntity.setOriginalDealPoint1(null);

        // 元取引ポイント数２
        commonResponseHisEntity.setOriginalDealPoint2(null);

        // 共通リクエスト通信履歴テーブル登録
        commonHistoryResponseDao.insert(commonResponseHisEntity);

        return commonResponseHisEntity;
    }

    /**
     * <p>
     * 対面のクレジット通信履歴テーブル登録。
     * </p>
     *
     * @param paymentResponse 決済共通レスポンス
     * @param realDealHistoryEntity 対面取引履歴
     * @param userEntity ユーザー情報
     * @param commonResponseHisEntity 共通レスポンス通信履歴
     * @param tenantSession 決済共通レスポンス
     */
    private static void insertCreditCommHisResReal(
        PaymentResponse paymentResponse,
        RealDealHistoryEntity realDealHistoryEntity,
        UserEntity userEntity,
        CommonResponseHisEntity commonResponseHisEntity,
        Session tenantSession) {

        CreditCommHisResDao creditCommHisResDao =
            new CreditCommHisResDao(tenantSession);
        CreditCommHisResEntity creditCommHisResEntity =
            new CreditCommHisResEntity();

        // （SYS）登録ユーザ
        creditCommHisResEntity.setRegisterUserEntity(userEntity);

        // （SYS）登録日時
        creditCommHisResEntity.setRegisteredDate(DateUtility.getCurrentDate());

        // 3-D ECI
        creditCommHisResEntity.setEci(null);

        // レジクーポン発行フラグ
        String couponFlag = paymentResponse.getValue(PaymentResponse.Keys.Credit.COUPONFLAG);
        if (PaymentConst.Common.FLG_ON.equals(couponFlag)) {
            // フラグON値の時true
            creditCommHisResEntity.setCouponReportFlg(true);
        } else if (PaymentConst.Common.FLG_OFF.equals(couponFlag)) {
            // フラグOFF値の時false
            creditCommHisResEntity.setCouponReportFlg(false);
        } // どちらでもなければnull

        // レジクーポンURL1
        creditCommHisResEntity.setCouponUrl1(null);

        // レジクーポンURL2
        creditCommHisResEntity.setCouponUrl2(null);

        // レジクーポンURL3
        creditCommHisResEntity.setCouponUrl3(null);

        // レジクーポンURL4
        creditCommHisResEntity.setCouponUrl4(null);

        // レジクーポンURL5
        creditCommHisResEntity.setCouponUrl5(null);

        // レジクーポンURL6
        creditCommHisResEntity.setCouponUrl6(null);

        // レジクーポンURL7
        creditCommHisResEntity.setCouponUrl7(null);

        // レジクーポンURL8
        creditCommHisResEntity.setCouponUrl8(null);

        // レジクーポンURL9
        creditCommHisResEntity.setCouponUrl9(null);

        // レジクーポンURL10
        creditCommHisResEntity.setCouponUrl10(null);

        // レジクーポン企画番号1
        creditCommHisResEntity.setCouponPromotionNo1(paymentResponse.getValue(PaymentResponse.Keys.Common.COUPONNO1));

        // レジクーポン企画番号2
        creditCommHisResEntity.setCouponPromotionNo2(paymentResponse.getValue(PaymentResponse.Keys.Common.COUPONNO2));

        // レジクーポン企画番号3
        creditCommHisResEntity.setCouponPromotionNo3(paymentResponse.getValue(PaymentResponse.Keys.Common.COUPONNO3));

        // レジクーポン企画番号4
        creditCommHisResEntity.setCouponPromotionNo4(paymentResponse.getValue(PaymentResponse.Keys.Common.COUPONNO4));

        // レジクーポン企画番号5
        creditCommHisResEntity.setCouponPromotionNo5(paymentResponse.getValue(PaymentResponse.Keys.Common.COUPONNO5));

        // レジクーポン企画番号6
        creditCommHisResEntity.setCouponPromotionNo6(paymentResponse.getValue(PaymentResponse.Keys.Common.COUPONNO6));

        // レジクーポン企画番号7
        creditCommHisResEntity.setCouponPromotionNo7(paymentResponse.getValue(PaymentResponse.Keys.Common.COUPONNO7));

        // レジクーポン企画番号8
        creditCommHisResEntity.setCouponPromotionNo8(paymentResponse.getValue(PaymentResponse.Keys.Common.COUPONNO8));

        // レジクーポン企画番号9
        creditCommHisResEntity.setCouponPromotionNo9(paymentResponse.getValue(PaymentResponse.Keys.Common.COUPONNO9));

        // レジクーポン企画番号10
        creditCommHisResEntity.setCouponPromotionNo10(paymentResponse.getValue(PaymentResponse.Keys.Common.COUPONNO10));

        // サービス事業者UID
        creditCommHisResEntity.setServiceProviderUid(ServiceProvider.JCN.getUid());

        // 仕向先会社コード
        // 提携・非提携フラグ
        if (realDealHistoryEntity != null) {
            creditCommHisResEntity.setDestinationCoCd(realDealHistoryEntity.getDstCoCdMemStoreCoCd());
            creditCommHisResEntity.setAffiliatedFlg(realDealHistoryEntity.isAffiliatedCardFlg());
        }

        // 共通レスポンス通信履歴
        creditCommHisResEntity.setCommonResponseHisEntity(commonResponseHisEntity);

        // クレジット通信履歴テーブル登録
        creditCommHisResDao.insert(creditCommHisResEntity);

    }

    /**
     * 非対面の通信履歴の出力（端末-GW間[応答]）。
     *
     * @param paymentRequest 決済共通リクエスト情報,
     * @param paymentResponse 決済共通レスポンス情報
     * @param commId 通信ID
     * @param webDealUid 非対面取引UID
     * @param webDealHistoryUid 非対面取引履歴UID
     * @param orgWebDealEntity 元非対面取引
     * @param userEntity ユーザー
     * @param commonRequestHistoryEntity 共通リクエスト通信履歴
     * @param tenantSession テナントセッション
     *
     */
    public static void insertResponseHistoryWeb(
        PaymentRequest paymentRequest,
        PaymentResponse paymentResponse,
        long commId,
        Long webDealUid,
        Long webDealHistoryUid,
        WebDealEntity orgWebDealEntity,
        UserEntity userEntity,
        CommonRequestHistoryEntity commonRequestHistoryEntity,
        Session tenantSession) {

        if (commonRequestHistoryEntity == null) {
            return;
        }

        Transaction transaction = null;
        try {
            // トランザクションの開始
            transaction = tenantSession.beginTransaction();

            // 更新した取引情報の取得
            WebDealEntity webDealEntity = null;
            WebDealHistoryEntity webDealHistoryEntity = null;

            if (webDealUid != null) {
                WebDealDao webDealDao = new WebDealDao(tenantSession);
                webDealEntity = webDealDao.get(WebDealEntity.class, webDealUid);
            }
            if (webDealHistoryUid != null) {
                WebDealHistoryDao webDealHistoryDao = new WebDealHistoryDao(tenantSession);
                webDealHistoryEntity = webDealHistoryDao.get(WebDealHistoryEntity.class, webDealHistoryUid);
            }

            // 共通レスポンス通信履歴テーブル登録
            CommonResponseHisEntity commonResponseHisEntity =
                insertCommonResponseHisWeb(paymentRequest,
                    paymentResponse,
                    commId,
                    webDealEntity,
                    orgWebDealEntity,
                    webDealHistoryEntity,
                    userEntity,
                    commonRequestHistoryEntity,
                    tenantSession);

            // クレジット通信履歴(レスポンス)登録
            insertCreditCommHisResWeb(paymentResponse,
                webDealEntity,
                userEntity,
                commonResponseHisEntity,
                tenantSession);

            // 共通リクエスト通信履歴カード番号（暗号化）更新
            if (webDealEntity != null && webDealEntity.getHoldingCardEntity() != null) {
                updateCommonRequestHistoryCardNo(
                    commonRequestHistoryEntity.getCommonRequestHistoryUid(),
                    webDealEntity.getHoldingCardEntity().getCardNoEncryption(),
                    tenantSession);
            }

            transaction.commit();

        } finally {
            if (transaction != null) {
                if (transaction.isActive()) {
                    transaction.rollback();
                }
            }
        }
    }

    /**
     * <p>
     * 非対面の共通レスポンス通信履歴テーブル登録。
     * </p>
     *
     * @param paymentRequest 決済共通リクエスト情報
     * @param paymentResponse 決済共通レスポンス情報
     * @param commId 通信ID
     * @param webDealEntity 非対面取引
     * @param orgWebDealEntity 元非対面取引
     * @param webDealHistoryEntity 非対面取引履歴
     * @param userEntity ユーザー
     * @param commonRequestHistoryEntity 共通リクエスト通信履歴
     * @param tenantSession テナントセッション
     */
    private static CommonResponseHisEntity insertCommonResponseHisWeb(
        PaymentRequest paymentRequest,
        PaymentResponse paymentResponse,
        long commId,
        WebDealEntity webDealEntity,
        WebDealEntity orgWebDealEntity,
        WebDealHistoryEntity webDealHistoryEntity,
        UserEntity userEntity,
        CommonRequestHistoryEntity commonRequestHistoryEntity,
        Session tenantSession) {

        CommonResponseHistoryDao commonHistoryResponseDao =
            new CommonResponseHistoryDao(tenantSession);
        CommonResponseHisEntity commonResponseHisEntity =
            new CommonResponseHisEntity();

        // 操作種別コードを取得
        String operationTypeCode = StringUtils.defaultString(paymentRequest.getHeader()
            .getOperationType());
        OperateType operateType = OperateType.fromCode(PaymentType.CREDIT, operationTypeCode);

        // （SYS）登録ユーザ
        commonResponseHisEntity.setRegisterUserEntity(userEntity);

        // （SYS）登録日時
        commonResponseHisEntity.setRegisteredDate(DateUtility.getCurrentDate());

        // 通信ID
        commonResponseHisEntity.setCommId(commId);

        // センタ処理時刻
        commonResponseHisEntity.setCenterProcessDate(
            DateUtility.convertYYYYMMDDHHMMSSToDate(
                paymentResponse.getValue(PaymentResponse.Keys.Credit.CENTERPROCTIME)));

        // 結果コード
        String resultCd = null;

        // 結果種別
        boolean resultType = false;

        // 共通リクエスト通信履歴
        commonResponseHisEntity.setCommonRequestHistoryEntity(commonRequestHistoryEntity);

        // 非対面
        resultCd = paymentResponse.getValue(PaymentResponse.Keys.Credit.WEB_ERRORID);
        if (PaymentErrorCode.Credit.OL_SUCCESS.equals(resultCd)) {
            resultType = true;
            // 確定カード番号マスク
            if (webDealEntity != null) {
                commonResponseHisEntity.setFixedCardNoMask(webDealEntity.getCardNoMask());
            }
            if (NORMAL_DEAL.contains(operateType) || AMOUNT_CHANGE.contains(operateType)) {
                // 確定取引金額
                if (webDealEntity != null) {
                    commonResponseHisEntity.setFixedDealAmount(webDealEntity.getDealAmount());
                }
            }
            if (DEAL_CANCEL.contains(operateType) || AMOUNT_CHANGE.contains(operateType)) {
                if (orgWebDealEntity != null) {
                    // 元取引カード番号マスク
                    commonResponseHisEntity.setOriginalDealCardNoMask(orgWebDealEntity.getCardNoMask());
                    // 元取引金額
                    commonResponseHisEntity.setOriginalDealAmount(orgWebDealEntity.getDealAmount());
                }

                Integer originalOperateTypeUid = null;
                if (OperateType.CREDIT_WEB_AUTH_REVOKE == operateType) {
                    originalOperateTypeUid = OperateType.CREDIT_WEB_AUTH.getUid();

                } else if (OperateType.CREDIT_WEB_CAPTURE_REVOKE == operateType) {
                    originalOperateTypeUid = OperateType.CREDIT_WEB_CAPTURE.getUid();

                } else if (OperateType.CREDIT_WEB_CAPTURE_RESERVE_REVOKE == operateType) {
                    originalOperateTypeUid = OperateType.CREDIT_WEB_CAPTURE_RESERVE.getUid();

                } else if (OperateType.CREDIT_WEB_AUTH_AMOUNT_CHANGE == operateType) {
                    originalOperateTypeUid = OperateType.CREDIT_WEB_AUTH.getUid();

                } else if (OperateType.CREDIT_WEB_CAPTURE_AMOUNT_CHANGE == operateType) {
                    originalOperateTypeUid = OperateType.CREDIT_WEB_CAPTURE.getUid();
                }

                // 元取引操作種別
                commonResponseHisEntity.setOriginalOperateTypeUid(originalOperateTypeUid);
            }

        }

        // 結果コード
        commonResponseHisEntity.setResultCd(resultCd);

        // 結果種別
        commonResponseHisEntity.setResultType(resultType);

        // 対面取引履歴
        commonResponseHisEntity.setRealDealHistoryEntity(null);

        // 非対面取引履歴
        commonResponseHisEntity.setWebDealHistoryEntity(webDealHistoryEntity);

        // 共通リクエスト通信履歴テーブル登録
        commonHistoryResponseDao.insert(commonResponseHisEntity);

        return commonResponseHisEntity;
    }

    /**
     * <p>
     * 非対面のクレジット通信履歴テーブル登録。
     * </p>
     *
     * @param paymentResponse 決済共通レスポンス
     * @param webDealEntity 非対面取引
     * @param userEntity ユーザー情報
     * @param commonResponseHisEntity 共通レスポンス通信履歴
     * @param tenantSession 決済共通レスポンス
     */
    private static void insertCreditCommHisResWeb(
        PaymentResponse paymentResponse,
        WebDealEntity webDealEntity,
        UserEntity userEntity,
        CommonResponseHisEntity commonResponseHisEntity,
        Session tenantSession) {

        CreditCommHisResDao creditCommHisResDao =
            new CreditCommHisResDao(tenantSession);
        CreditCommHisResEntity creditCommHisResEntity =
            new CreditCommHisResEntity();

        // （SYS）登録ユーザ
        creditCommHisResEntity.setRegisterUserEntity(userEntity);

        // （SYS）登録日時
        creditCommHisResEntity.setRegisteredDate(DateUtility.getCurrentDate());

        // 3-D ECI
        creditCommHisResEntity.setEci(paymentResponse.getValue(PaymentResponse.Keys.Credit.WEB_3D_ECI));

        // レジクーポン発行フラグ
        String couponFlag = paymentResponse.getValue(PaymentResponse.Keys.Credit.COUPONFLAG);
        if (PaymentConst.Common.FLG_ON.equals(couponFlag)) {
            // フラグON値の時true
            creditCommHisResEntity.setCouponReportFlg(true);
        } else if (PaymentConst.Common.FLG_OFF.equals(couponFlag)) {
            // フラグOFF値の時false
            creditCommHisResEntity.setCouponReportFlg(false);
        } // どちらでもなければnull

        // レジクーポンURL1
        creditCommHisResEntity.setCouponUrl1(paymentResponse.getValue(PaymentResponse.Keys.Common.COUPONURL1));

        // レジクーポンURL2
        creditCommHisResEntity.setCouponUrl2(paymentResponse.getValue(PaymentResponse.Keys.Common.COUPONURL2));

        // レジクーポンURL3
        creditCommHisResEntity.setCouponUrl3(paymentResponse.getValue(PaymentResponse.Keys.Common.COUPONURL3));

        // レジクーポンURL4
        creditCommHisResEntity.setCouponUrl4(paymentResponse.getValue(PaymentResponse.Keys.Common.COUPONURL4));

        // レジクーポンURL5
        creditCommHisResEntity.setCouponUrl5(paymentResponse.getValue(PaymentResponse.Keys.Common.COUPONURL5));

        // レジクーポンURL6
        creditCommHisResEntity.setCouponUrl6(paymentResponse.getValue(PaymentResponse.Keys.Common.COUPONURL6));

        // レジクーポンURL7
        creditCommHisResEntity.setCouponUrl7(paymentResponse.getValue(PaymentResponse.Keys.Common.COUPONURL7));

        // レジクーポンURL8
        creditCommHisResEntity.setCouponUrl8(paymentResponse.getValue(PaymentResponse.Keys.Common.COUPONURL8));

        // レジクーポンURL9
        creditCommHisResEntity.setCouponUrl9(paymentResponse.getValue(PaymentResponse.Keys.Common.COUPONURL9));

        // レジクーポンURL10
        creditCommHisResEntity.setCouponUrl10(paymentResponse.getValue(PaymentResponse.Keys.Common.COUPONURL10));

        // レジクーポン企画番号1
        creditCommHisResEntity.setCouponPromotionNo1(paymentResponse.getValue(PaymentResponse.Keys.Common.COUPONNO1));

        // レジクーポン企画番号2
        creditCommHisResEntity.setCouponPromotionNo2(paymentResponse.getValue(PaymentResponse.Keys.Common.COUPONNO2));

        // レジクーポン企画番号3
        creditCommHisResEntity.setCouponPromotionNo3(paymentResponse.getValue(PaymentResponse.Keys.Common.COUPONNO3));

        // レジクーポン企画番号4
        creditCommHisResEntity.setCouponPromotionNo4(paymentResponse.getValue(PaymentResponse.Keys.Common.COUPONNO4));

        // レジクーポン企画番号5
        creditCommHisResEntity.setCouponPromotionNo5(paymentResponse.getValue(PaymentResponse.Keys.Common.COUPONNO5));

        // レジクーポン企画番号6
        creditCommHisResEntity.setCouponPromotionNo6(paymentResponse.getValue(PaymentResponse.Keys.Common.COUPONNO6));

        // レジクーポン企画番号7
        creditCommHisResEntity.setCouponPromotionNo7(paymentResponse.getValue(PaymentResponse.Keys.Common.COUPONNO7));

        // レジクーポン企画番号8
        creditCommHisResEntity.setCouponPromotionNo8(paymentResponse.getValue(PaymentResponse.Keys.Common.COUPONNO8));

        // レジクーポン企画番号9
        creditCommHisResEntity.setCouponPromotionNo9(paymentResponse.getValue(PaymentResponse.Keys.Common.COUPONNO9));

        // レジクーポン企画番号10
        creditCommHisResEntity.setCouponPromotionNo10(paymentResponse.getValue(PaymentResponse.Keys.Common.COUPONNO10));

        // サービス事業者UID
        creditCommHisResEntity.setServiceProviderUid(ServiceProvider.JCN.getUid());

        // 仕向先会社コード
        // 提携・非提携フラグ
        if (webDealEntity != null) {
            creditCommHisResEntity.setDestinationCoCd(webDealEntity.getMemberStoreCoCd());
            creditCommHisResEntity.setAffiliatedFlg(webDealEntity.isAffiliatedCardFlg());
        }

        // 共通レスポンス通信履歴
        creditCommHisResEntity.setCommonResponseHisEntity(commonResponseHisEntity);

        // クレジット通信履歴テーブル登録
        creditCommHisResDao.insert(creditCommHisResEntity);

    }

    /**
     * <p>
     * 外部サービス通信エラー履歴を登録する。
     * </p>
     *
     * @param tenantSession テナントスキーマ用Session
     * @param capsRequest CAPSオーソリリクエスト
     * @param capsResponse CAPSオーソリレスポンス
     * @param commId 通信ID
     * @param userEntity ユーザー情報
     * @param commonRequestHisEntity 共通リクエスト通信履歴
     */
    public static void insertServiceCommErrorHis(
        CapsRequestBase capsRequest,
        CapsResponseBase capsResponse,
        long commId,
        UserEntity userEntity,
        CommonRequestHistoryEntity commonRequestHisEntity,
        Session tenantSession) {

        Transaction transaction = null;
        try {
            // トランザクションの開始
            transaction = tenantSession.beginTransaction();

            if (capsResponse != null && capsResponse.isSuccess()) {
                // 正常終了時は通信履歴に残さない
                return;
            }

            PaymentLogger logger = PaymentLogger.getLogger(PaymentLogicCreditCommons.class);
            logger.info("通信履歴の出力（GW間-外部サービス送受信）: commId=" + commId);

            ServiceCommErrorHisEntity serviceCommErrorHisEntity =
                new ServiceCommErrorHisEntity();

            // 通信ID
            serviceCommErrorHisEntity.setCommId(commId);

            // リクエスト
            String request = CapsLog.createLog(capsRequest);
            serviceCommErrorHisEntity.setRequest(request);

            if (capsResponse != null) {
                // レスポンス内容
                String response = CapsLog.createLog(capsResponse);
                serviceCommErrorHisEntity.setResponse(response);

                // レスポンスコード
                serviceCommErrorHisEntity.setResponseCd(capsResponse.getResponseCode());
            }

            // 決済リクエスト通信履歴
            serviceCommErrorHisEntity.setCommonRequestHistoryEntity(commonRequestHisEntity);

            // 登録日時
            serviceCommErrorHisEntity.setRegisteredDate(DateUtility.getCurrentDate());

            // 登録ユーザー
            serviceCommErrorHisEntity.setRegisterUserEntity(userEntity);

            ServiceCommErrorHisDao dao =
                new ServiceCommErrorHisDao(tenantSession);
            dao.insert(serviceCommErrorHisEntity);

            transaction.commit();

        } finally {
            if (transaction != null) {
                if (transaction.isActive()) {
                    transaction.rollback();
                }
            }
        }

    }


    /**
     * <p>
     * 外部サービス通信エラー履歴を登録する。
     * </p>
     *
     * @param tenantSession テナントスキーマ用Session
     * @param mpiRequest MPIリクエスト
     * @param mpiResponse MPIレスポンス
     * @param commId 通信ID
     * @param userEntity ユーザー情報
     * @param commonRequestHisEntity 共通リクエスト通信履歴
     */
    public static void insertServiceCommErrorHis(
        MpiRequestBase mpiRequest,
        MpiResponseBase mpiResponse,
        long commId,
        UserEntity userEntity,
        CommonRequestHistoryEntity commonRequestHisEntity,
        Session tenantSession) {

        Transaction transaction = null;
        try {
            // トランザクションの開始
            transaction = tenantSession.beginTransaction();

            if (mpiResponse != null && mpiResponse.isSuccess()) {
                // 正常終了時は通信履歴に残さない
                return;
            }

            PaymentLogger logger = PaymentLogger.getLogger(PaymentLogicCreditCommons.class);
            logger.info("通信履歴の出力（GW間-外部サービス送受信）: commId=" + commId);

            ServiceCommErrorHisEntity serviceCommErrorHisEntity =
                new ServiceCommErrorHisEntity();

            // 通信ID
            serviceCommErrorHisEntity.setCommId(commId);

            // リクエスト
            String request = MpiLog.createLog(mpiRequest);
            serviceCommErrorHisEntity.setRequest(request);

            if (mpiResponse != null) {
                // レスポンス内容
                String response = MpiLog.createLog(mpiResponse);
                serviceCommErrorHisEntity.setResponse(response);

                // レスポンスコード
                serviceCommErrorHisEntity.setResponseCd(mpiResponse.getResult());
            }

            // 決済リクエスト通信履歴
            serviceCommErrorHisEntity.setCommonRequestHistoryEntity(commonRequestHisEntity);

            // 登録日時
            serviceCommErrorHisEntity.setRegisteredDate(DateUtility.getCurrentDate());

            // 登録ユーザー
            serviceCommErrorHisEntity.setRegisterUserEntity(userEntity);

            ServiceCommErrorHisDao dao =
                new ServiceCommErrorHisDao(tenantSession);
            dao.insert(serviceCommErrorHisEntity);

            transaction.commit();

        } finally {
            if (transaction != null) {
                if (transaction.isActive()) {
                    transaction.rollback();
                }
            }
        }

    }

    /**<p>共通リクエスト通信履歴のカード番号（暗号化）を更新。</p>
     *
     * @param commonRequestHistoryUid 共通リクエスト通信履歴UID
     * @param cardNoEncryption カード番号（暗号化）
     * @param tenantSession テナントセッション
     */
    private static void updateCommonRequestHistoryCardNo(
        long commonRequestHistoryUid,
        String cardNoEncryption,
        Session tenantSession) {
        // 共通リクエスト通信履歴
        CommonRequestHistoryDao commonHistoryRequestDao =
            new CommonRequestHistoryDao(tenantSession);

        CommonRequestHistoryEntity commonRequestHistoryEntity =
            commonHistoryRequestDao.getAndLock(CommonRequestHistoryEntity.class, commonRequestHistoryUid);
        // カード番号（暗号化）
        commonRequestHistoryEntity.setCardNoEncryption(cardNoEncryption);
        // 共通リクエスト通信履歴テーブル更新
        commonHistoryRequestDao.update(commonRequestHistoryEntity);
    }

    /**
     * <p>
     * 契約有効性チェック(エラーコード変換有り).
     * </p>
     *
     * @param terminalId 端末ID（非対面の場合は店舗ID）
     * @param terminalTypeUid 端末種別UID（DLL, Web端末、専用端末）
     * @param storeTypeUid 店舗種別UID（実店舗、Web店舗）
     * @param commonSession 共通スキーマセッション
     * @throws PaymentException 決済サービス例外
     */
    public static void validContract(String terminalId,
        int terminalTypeUid,
        int storeTypeUid,
        Session commonSession) throws PaymentException {

        try {

            // 必須チェック：端末ID
            if (!PaymentValidators.NOT_EMPTY.validate(terminalId)) {
                throw new PaymentException(PaymentErrorCode.Credit.ERR_CMN_TERMINAL_ID_EMPTY);
            }

            // 端末の有効判定
            TerminalDao terminalDao = new TerminalDao(commonSession);
            TerminalDto terminalDto = terminalDao.findAvailableTerminalByTerminalId(terminalId);

            if (terminalDto == null) {
                throw new PaymentException(PaymentErrorCode.Credit.ERR_CMN_TERMINAL_NOT_EXIST);
            }

            // 端末状態が「使用中」以外の場合
            if (TerminalStatus.USED.getUid() != terminalDto.getTerminalStatusUid()) {
                throw new PaymentException(PaymentErrorCode.Credit.ERR_CMN_TERMINAL_STATUS_UNAVAILABLE);
            }

            Date currentDay = DateUtility.getCurrentDay();
            // 端末.利用開始日が現在日時より後の場合
            if (terminalDto.getUseStartDay() != null
                && !(terminalDto.getUseStartDay().compareTo(currentDay) <= 0)) {
                throw new PaymentException(PaymentErrorCode.Credit.ERR_CMN_TERMINAL_OUT_OF_TERM_START);
            }

            // 端末.利用終了日が設定されていて、現在日時より前の場合
            if (terminalDto.getUseEndDay() != null
                && !(0 <= terminalDto.getUseEndDay().compareTo(currentDay))) {
                throw new PaymentException(PaymentErrorCode.Credit.ERR_CMN_TERMINAL_OUT_OF_TERM_END);
            }

            // 端末分類の判定
            BigInteger terminalCategoryUid = terminalDto.getTerminalCategoryUid();
            TerminalCategoryDao terminalCategoryDao = new TerminalCategoryDao(commonSession);
            TerminalCategoryEntity terminalCategoryEntity =
                terminalCategoryDao.get(TerminalCategoryEntity.class, terminalCategoryUid.longValue());

            if (terminalCategoryEntity != null
                && terminalTypeUid != terminalCategoryEntity.getTerminalTypeUid().intValue()) {
                throw new PaymentException(PaymentErrorCode.Credit.ERR_CMN_TERMINAL_CATEGORY_NOT_EXIST);
            }

            // 店舗の有効判定
            StoreDao storeDao = new StoreDao(commonSession);
            StoreDto storeDto = storeDao.findAvailableDempartmentUidByStoreUid(terminalDto.getStoreUid());

            if (storeDto == null) {
                throw new PaymentException(PaymentErrorCode.Credit.ERR_CMN_STORE_NOT_EXIST);
            }

            // 店舗状態が「使用中」以外の場合
            if (StoreStatus.USED.getUid() != storeDto.getStoreStatusUid()) {
                throw new PaymentException(PaymentErrorCode.Credit.ERR_CMN_STORE_STATUS_UNAVAILABLE);
            }

            // 店舗.店舗種別が店舗種別UIDと異なる場合
            if (storeTypeUid != storeDto.getStoreTypeUid()) {
                throw new PaymentException(PaymentErrorCode.Credit.ERR_CMN_DIFFERENT_STORE_TYPE);
            }

            // 所属の有効判定
            DepartmentDao departmentDao = new DepartmentDao(commonSession);
            DepartmentDto departmentDto =
                departmentDao.findAvailableDempartmentByDempartmentUid(storeDto.getDepartmentUid());

            if (departmentDto == null) {
                throw new PaymentException(PaymentErrorCode.Credit.ERR_CMN_DEPARTMENT_NOT_EXIST);
            }

            // 所属状態が「使用中」以外の場合
            if (DepartmentStatus.USED.getUid() != departmentDto.getDepartmentStatusUid()) {
                throw new PaymentException(PaymentErrorCode.Credit.ERR_CMN_DEPARTMENT_STATUS_UNAVAILABLE);
            }

            // 契約企業の有効判定
            ClientCompanyDao clientCompanyDao = new ClientCompanyDao(commonSession);
            ClientCompanyDto clientCompanyDto =
                clientCompanyDao.findAvailableClientCompanyByClientCompanyUid(departmentDto.getClientCompanyUid());

            if (clientCompanyDto == null) {
                throw new PaymentException(PaymentErrorCode.Credit.ERR_CMN_CLIENT_COMPANY_NOT_EXIST);
            }

            // 契約企業状態が「使用中」以外の場合
            if (ClientCompanyStatus.USED.getUid() != clientCompanyDto.getClientCompanyStatusUid()) {
                throw new PaymentException(PaymentErrorCode.Credit.ERR_CMN_CLIENT_STATUS_UNAVAILABLE);
            }

        } catch (HibernateException he) {
            throw new PaymentException(PaymentErrorCode.Credit.ERR_CMN_VALID_CONTRACT_DB_ERROR, he);
        }

    }




}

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
