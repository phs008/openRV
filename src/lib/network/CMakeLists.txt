#
# Copyright (C) 2022  Autodesk, Inc. All Rights Reserved.
#
# SPDX-License-Identifier: Apache-2.0
#
ADD_SUBDIRECTORY(TwkQtChat)

IF(RV_TARGET_WINDOWS)
  FIND_PATH(
    RV_BONJOUR_INCLUDE_DIR
    dns_sd.h
    PATHS
      "$ENV{PROGRAMFILES}/Bonjour SDK/Include"
      "$ENV{PROGRAMFILES}/Bonjour Print Services SDK for Windows v2.0.2/Include"
    NO_CACHE
  )

  IF(RV_BONJOUR_INCLUDE_DIR)
    ADD_SUBDIRECTORY(QtBonjour)
  ELSE()
    MESSAGE(WARNING "Bonjour SDK not found, disabling QtBonjour on Windows.")
  ENDIF()
ELSE()
  ADD_SUBDIRECTORY(QtBonjour)
ENDIF()
