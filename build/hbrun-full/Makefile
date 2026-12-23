PKGNAME = hbrun-full
PKGVER  = 3.2.1dev
PKGBLD  = +static
DEPENDS = harbour-core

# contribs never linked in; hbcurl: system libcurl is not static/musl,
# hbduckdb: libduckdb is a shared library
HBRUN_SKIP ?= hbcurl hbduckdb

TOPDIR  = ../..
include $(TOPDIR)/common.mk
include $(TOPDIR)/pmgr.mk

WORKDIR = ../harbour-contribs/tree
SOURCES = master.tar.gz
SRCURL  = https://github.com/harbour/core/archive/refs/heads

include $(TOPDIR)/hbarch.mk

ifeq (,$(wildcard ../harbour-contribs/tree/contrib/.))
	_CONTRIB_EXTRACT := std-extract
	_CONTRIB_MV := rm -f $(WORKDIR) && mv core-master $(WORKDIR)
endif

include $(TOPDIR)/hbinfo.mk

do-fetch: std-fetch

do-extract: $(_CONTRIB_EXTRACT)
	$(_CONTRIB_MV)

do-patch: #fix-configure

do-config:

do-build:
	sh ./gen-hbrun-ext.sh "$(PKGDEST)/harbour/contrib" \
		"$(PKGDEST)/harbour/lib/$(HBPK_PLATFORM)/$(HBPK_COMPILER)" \
		"$(PKGDEST)/lib" "$(HBRUN_SKIP)"
	cd $(WORKDIR)/utils/hbrun && \
	$(HBMK) hbrun.hbp $(CURDIR)/hbrun_ext.hbp -fullstatic -o$(CURDIR)/hbrun-full
	-./hbrun-full$(_EXT) ./hbrun_check.prg

do-pkginst:
	mkdir -p dest/bin
	cp hbrun-full$(_EXT) dest/bin
