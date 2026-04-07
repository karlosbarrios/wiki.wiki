cat STAR_mp_gob_gt.crt \
SectigoPublicServerAuthenticationCADVR36.crt \
USERTrustRSACertificationAuthority.crt \
SectigoPublicServerAuthenticationRootR46_USERTrust.crt > fullchain.pem

cat wild_mp_gob_gt.key > privkey.pem