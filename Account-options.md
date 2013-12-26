Account Options are general purpose settings which can be explicit or implicitly used across your account when modifying resources. This resource is a singleton instance and may neither be POSTed to or DELETEd

### Attributes

**id** (string, UUID) Unique Account Option ID. Discover this id by listing the resource /rest/account_option

**avatar**	String, URL	User Avatar

**timezone**	String	IANA UTC Offset or TZ eg: UTC+04:00 or Asia/Dubai

**bip_domain_id**	String	Bip Create, Default Domain ID

**bip_type**	String	Bip Create, Default Type

**bip_config**	Object	Bip Create, Default Config (must honor bip_type)

**bip_end_life**	Object	Bip Create, Default End Life Object

**bip_expire_behaviour**	String	Action to take on a bip once it expires, One of pause or delete

**bip_hub**	Object	Bip Create, Default Hub (minus source transforms)