package jp.co.dnp.pssgw.payment.core.db.entity.tenant;

import java.util.Date;
import javax.persistence.Access;
import javax.persistence.AccessType;
import javax.persistence.Column;
import javax.persistence.Entity;
import javax.persistence.FetchType;
import javax.persistence.GeneratedValue;
import javax.persistence.GenerationType;
import javax.persistence.Id;
import javax.persistence.JoinColumn;
import javax.persistence.ManyToOne;
import javax.persistence.OneToOne;
import javax.persistence.SequenceGenerator;
import javax.persistence.Table;
import javax.persistence.Temporal;
import javax.persistence.TemporalType;

import jp.co.dnp.pssgw.payment.core.db.entity.BaseEntity;
import jp.co.dnp.pssgw.payment.core.db.entity.common.UserEntity;

/**
 * <p>対面取引 エンティティ。</p>
 */
@Entity
@Table(name = "REAL_DEAL_TBL")
@Access(AccessType.FIELD)
public class RealDealEntity extends BaseEntity {

    /** 対面取引UID. */
    @Id
    @Column(name = "REAL_DEAL_UID")
    @GeneratedValue(
        strategy = GenerationType.AUTO,
        generator = "SEQ_REAL_DEAL_UID")
    @SequenceGenerator(
        name = "SEQ_REAL_DEAL_UID",
        sequenceName = "COMMON.SEQ_REAL_DEAL_UID",
        allocationSize = 1)
    private long realDealUid;

    /** ロックフラグ. */
    @Column(name = "LOCK_FLG")
    private boolean lock;

    /** 最終操作_対面取引履歴UID. */
    @OneToOne(
        fetch = FetchType.LAZY,
        cascade = { },
        orphanRemoval = false)
    @JoinColumn(name = "LAST_OPE_REAL_DEAL_HIS_UID")
    private RealDealHistoryEntity lastOperationRealDealHistoryEntity;

    /** 最終成功操作_対面取引履歴UID. */
    @OneToOne(
        fetch = FetchType.LAZY,
        cascade = { },
        orphanRemoval = false)
    @JoinColumn(name = "LAST_SUC_OPE_REAL_DEAL_HIS_UID")
    private RealDealHistoryEntity lastSuccessOperationRealDealHistoryEntity;

    /** 最終成功アドバイス_対面取引履歴UID. */
    @OneToOne(
        fetch = FetchType.LAZY,
        cascade = { },
        orphanRemoval = false)
    @JoinColumn(name = "LAST_SUC_ADV_REAL_DEAL_HIS_UID")
    private RealDealHistoryEntity lastSuccessAdviceRealDealHistoryEntity;

    /** 登録日時. */
    @Column(name = "REGISTERED_DATE")
    @Temporal(TemporalType.TIMESTAMP)
    private Date registeredDate;

    /** 登録ユーザ. */
    @ManyToOne(fetch = FetchType.LAZY)
    @JoinColumn(name = "REGISTER_USER_UID")
    private UserEntity registerUserEntity;

    /** 更新日時. */
    @Column(name = "MODIFIED_DATE")
    @Temporal(TemporalType.TIMESTAMP)
    private Date modifiedDate;

    /** 更新ユーザ. */
    @ManyToOne(fetch = FetchType.LAZY)
    @JoinColumn(name = "MODIFY_USER_UID")
    private UserEntity modifyUserEntity;

    /**
     * <p>Hibernate 用引数なしコンストラクタ。</p>
     *
     */
    public RealDealEntity() {
        // Hibernate 用引数なしコンストラクタ
    }

    /**
     * 対面取引UID.を取得します。
     * @return 対面取引UID.
     */
    public long getRealDealUid() {
        return realDealUid;
    }

    /**
     * 対面取引UID.を設定します。
     * @param realDealUid 対面取引UID.
     */
    public void setRealDealUid(long realDealUid) {
        this.realDealUid = realDealUid;
    }

    /**
     * ロックフラグ.を取得します。
     * @return ロックフラグ.
     */
    public boolean isLock() {
        return lock;
    }

    /**
     * ロックフラグ.を設定します。
     * @param lock ロックフラグ.
     */
    public void setLock(boolean lock) {
        this.lock = lock;
    }

    /**
     * 最終操作_対面取引履歴UID.を取得します。
     * @return 最終操作_対面取引履歴UID.
     */
    public RealDealHistoryEntity getLastOperationRealDealHistoryEntity() {
        return lastOperationRealDealHistoryEntity;
    }

    /**
     * 最終操作_対面取引履歴UID.を設定します。
     * @param lastOperationRealDealHistoryEntity 最終操作_対面取引履歴UID.
     */
    public void setLastOperationRealDealHistoryEntity(RealDealHistoryEntity lastOperationRealDealHistoryEntity) {
        this.lastOperationRealDealHistoryEntity = lastOperationRealDealHistoryEntity;
    }

    /**
     * 最終成功操作_対面取引履歴UID.を取得します。
     * @return 最終成功操作_対面取引履歴UID.
     */
    public RealDealHistoryEntity getLastSuccessOperationRealDealHistoryEntity() {
        return lastSuccessOperationRealDealHistoryEntity;
    }

    /**
     * 最終成功操作_対面取引履歴UID.を設定します。
     * @param lastSuccessOperationRealDealHistoryEntity 最終成功操作_対面取引履歴UID.
     */
    public void setLastSuccessOperationRealDealHistoryEntity(
        RealDealHistoryEntity lastSuccessOperationRealDealHistoryEntity) {
        this.lastSuccessOperationRealDealHistoryEntity = lastSuccessOperationRealDealHistoryEntity;
    }

    /**
     * 最終成功アドバイス_対面取引履歴UID.を取得します。
     * @return 最終成功アドバイス_対面取引履歴UID.
     */
    public RealDealHistoryEntity getLastSuccessAdviceRealDealHistoryEntity() {
        return lastSuccessAdviceRealDealHistoryEntity;
    }

    /**
     * 最終成功アドバイス_対面取引履歴UID.を設定します。
     * @param lastSuccessAdviceRealDealHistoryEntity 最終成功アドバイス_対面取引履歴UID.
     */
    public void setLastSuccessAdviceRealDealHistoryEntity(
        RealDealHistoryEntity lastSuccessAdviceRealDealHistoryEntity) {
        this.lastSuccessAdviceRealDealHistoryEntity = lastSuccessAdviceRealDealHistoryEntity;
    }

    /**
     * 登録日時.を取得します。
     * @return 登録日時.
     */
    public Date getRegisteredDate() {
        if (registeredDate == null) {
            return null;
        } else {
            return new Date(registeredDate.getTime());
        }
    }

    /**
     * 登録日時.を設定します。
     * @param registeredDate 登録日時.
     */
    public void setRegisteredDate(Date registeredDate) {
        if (registeredDate == null) {
            this.registeredDate = null;
        } else {
            this.registeredDate = new Date(registeredDate.getTime());
        }
    }

    /**
     * 登録ユーザ.を取得します。
     * @return 登録ユーザ.
     */
    public UserEntity getRegisterUserEntity() {
        return registerUserEntity;
    }

    /**
     * 登録ユーザ.を設定します。
     * @param registerUserEntity 登録ユーザ.
     */
    public void setRegisterUserEntity(UserEntity registerUserEntity) {
        this.registerUserEntity = registerUserEntity;
    }

    /**
     * 更新日時.を取得します。
     * @return 更新日時.
     */
    public Date getModifiedDate() {
        if (modifiedDate == null) {
            return null;
        } else {
            return new Date(modifiedDate.getTime());
        }
    }

    /**
     * 更新日時.を設定します。
     * @param modifiedDate 更新日時.
     */
    public void setModifiedDate(Date modifiedDate) {
        if (modifiedDate == null) {
            this.modifiedDate = null;
        } else {
            this.modifiedDate = new Date(modifiedDate.getTime());
        }
    }

    /**
     * 更新ユーザ.を取得します。
     * @return 更新ユーザ.
     */
    public UserEntity getModifyUserEntity() {
        return modifyUserEntity;
    }

    /**
     * 更新ユーザ.を設定します。
     * @param modifyUserEntity 更新ユーザ.
     */
    public void setModifyUserEntity(UserEntity modifyUserEntity) {
        this.modifyUserEntity = modifyUserEntity;
    }

}
