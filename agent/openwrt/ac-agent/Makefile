# OpenWrt package: AP-side agent (ac-agent).
#
# This repository's agent/openwrt directory is a feed root. On OpenWrt main a
# git feed can be pointed at that subdirectory:
#
#   src-git --root=agent/openwrt ac_agent https://github.com/naoki66/OpenWrt_AC-Controller.git
#
# Older feeds scripts (24.10 and earlier) have no --root flag; use a local
# checkout instead:
#
#   src-link ac_agent /path/to/ac-controller/agent/openwrt
#
# The release archive is shared with ac-controller and verified before unpacking.
#
# This package needs the packages feed for golang-package.mk.

include $(TOPDIR)/rules.mk

PKG_NAME:=ac-agent
PKG_VERSION:=0.8.2
PKG_RELEASE:=1
PKG_LICENSE:=MIT
PKG_LICENSE_FILES:=LICENSE
PKG_MAINTAINER:=naoki66 <naoki66@163.com>

PKG_SOURCE_VERSION:=03de04cf1a7680af20966a8de75e6b65ca0a87c2
PKG_SOURCE:=openwrt-ac-controller-$(PKG_SOURCE_VERSION).tar.gz
PKG_SOURCE_URL:=https://github.com/naoki66/OpenWrt_AC-Controller/releases/download/v0.8.2
PKG_HASH:=ad13049f93470841e86060492780925ee21d45e4da7bbea4b322cc60578b199e
UNPACK_CMD=gzip -dc $(DL_DIR)/$(PKG_SOURCE) | $(TAR) -xf - --strip-components=1 -C $(1)

PKG_BUILD_DEPENDS:=golang/host
PKG_BUILD_PARALLEL:=1

GO_PKG:=github.com/naoki66/ac-controller
GO_PKG_BUILD_PKG:=github.com/naoki66/ac-controller/agent/cmd/acagent
GO_PKG_LDFLAGS_X:= \
	github.com/naoki66/ac-controller/shared/version.Version=$(PKG_VERSION) \
	github.com/naoki66/ac-controller/shared/version.Commit=$(PKG_SOURCE_VERSION)
ifneq ($(strip $(AC_CONTROLLER_PUBKEY)),)
GO_PKG_LDFLAGS_X += github.com/naoki66/ac-controller/agent.FirmwareControllerKey=$(AC_CONTROLLER_PUBKEY)
endif

include $(INCLUDE_DIR)/package.mk
include $(TOPDIR)/feeds/packages/lang/golang/golang-package.mk

# Override the SDK's GOTOOLCHAIN=local for this package. Match the pinned go.mod.
GO_PKG_BUILD_VARS := $(filter-out GOTOOLCHAIN=%,$(GO_PKG_BUILD_VARS)) GOTOOLCHAIN=go1.27.5

define Package/ac-agent
  SECTION:=net
  CATEGORY:=Network
  TITLE:=Agent for the OpenWrt AC controller
  URL:=https://github.com/naoki66/OpenWrt_AC-Controller
  DEPENDS:=$(GO_ARCH_DEPENDS)
endef

define Package/ac-agent/conffiles
/etc/config/ac
endef

# GoBinPackage's default install would drop the binary under its build name
# ("acagent") in /usr/bin; the init script and every doc expect ac-agent in
# /usr/sbin, so install it explicitly.
define Package/ac-agent/install
	$(INSTALL_DIR) $(1)/usr/sbin
	$(INSTALL_BIN) $(GO_PKG_BUILD_BIN_DIR)/acagent $(1)/usr/sbin/ac-agent

	$(INSTALL_DIR) $(1)/etc/init.d
	$(INSTALL_BIN) ./files/ac-agent.init $(1)/etc/init.d/ac-agent

	$(INSTALL_DIR) $(1)/etc/config
	$(INSTALL_CONF) ./files/ac.config $(1)/etc/config/ac

	$(INSTALL_DIR) $(1)/lib/upgrade/keep.d
	$(INSTALL_DATA) ./files/ac-agent.keep $(1)/lib/upgrade/keep.d/ac-agent
endef

$(eval $(call GoBinPackage,ac-agent))
$(eval $(call BuildPackage,ac-agent))
