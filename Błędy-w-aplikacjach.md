### ActivityNotFoundException
| |Komenda       |
| :------------- |:-------------|
| Błąd | `git checkout error_1_activity_not_found && git checkout 5c80b0517c842c77d1c2ffe1998d84f719e97139` |
| Fix | `git reset --hard && git checkout error_1_activity_not_found && git checkout 058a0911fbc692176ae636a85980a150e2419d4a` |
| Porównanie | `git reset --hard && git checkout error_1_activity_not_found && git diff 5c80b0517c842c77d1c2ffe1998d84f719e97139..058a0911fbc692176ae636a85980a150e2419d4a` |

### NullPointerException
| |Komenda       |
| :------------- |:-------------|
| Błąd | `git checkout error_2_nullpointer && git checkout 0694202a0a094937ff28b0db8688be2ae7b133f4` |
| Fix | `git reset --hard && git checkout error_2_nullpointer && git checkout 25d4ae4ce8b7b450064e7f89f30b76710695ca79` |
| Porównanie | `git reset --hard && git checkout error_2_nullpointer && git diff 0694202a0a094937ff28b0db8688be2ae7b133f4..25d4ae4ce8b7b450064e7f89f30b76710695ca79` |

### IndexOutOfBoundsException
| |Komenda       |
| :------------- |:-------------|
| Błąd | `git checkout error_3_indexoutofbounds && git checkout 7f5405aa0d51db8e7659980156121edbe1c1a9f6` |
| Fix | `git reset --hard && git checkout error_3_indexoutofbounds && git checkout f0749b3a7ce65c397f08864b25e9a29b4d4c6864` |
| Porównanie | `git reset --hard && git checkout error_3_indexoutofbounds && git diff 7f5405aa0d51db8e7659980156121edbe1c1a9f6..f0749b3a7ce65c397f08864b25e9a29b4d4c6864` |

### IndexOutOfBoundsException_v2
| |Komenda       |
| :------------- |:-------------|
| Błąd | `git checkout error_3_indexoutofbounds_2 && git checkout 55cabc6dcc564d8d6e96f23e42b36f6e80b6d4c1` |
| Fix | `git reset --hard && git checkout error_3_indexoutofbounds_2 && git checkout 13121cf9ae2f65e73a5a1efc18a9fcee71ecb5a8` |
| Porównanie | `git reset --hard && git checkout error_3_indexoutofbounds_2 && git diff 55cabc6dcc564d8d6e96f23e42b36f6e80b6d4c1..13121cf9ae2f65e73a5a1efc18a9fcee71ecb5a8` |

### UnsupportedOperationException
| |Komenda       |
| :------------- |:-------------|
| Błąd | `git checkout error_4_unsupportedoperation && git checkout 18a09d761a266d84e0d15848e4a983f174ecbdf1` |
| Fix | `git reset --hard && git checkout error_4_unsupportedoperation && git checkout 5299e4243a34b28175da30b147c4788f5326d31f` |
| Porównanie | `git reset --hard && git checkout error_4_unsupportedoperation && git diff 18a09d761a266d84e0d15848e4a983f174ecbdf1..5299e4243a34b28175da30b147c4788f5326d31f` |

### InflateException
| |Komenda       |
| :------------- |:-------------|
| Błąd | `git checkout error_5_inflate && git checkout d712c49375cbb71f71d164d3e9a4b03433ceb547` |
| Fix | `git reset --hard && git checkout error_5_inflate && git checkout 940a56ed8aa27128ab0f9e96be43041f772ed1a7` |
| Porównanie | `git reset --hard && git checkout error_5_inflate && git diff d712c49375cbb71f71d164d3e9a4b03433ceb547..940a56ed8aa27128ab0f9e96be43041f772ed1a7` |

### NetworkOnMainThreadException
| |Komenda       |
| :------------- |:-------------|
| Błąd | `git checkout error_6_NetworkOnMainThreadException && git checkout c8cdaf3e25e14b356b12c8bf06905300c4515b69` |
| Fix_part1 | `git reset --hard && git checkout error_6_NetworkOnMainThreadException && git checkout 7281145c3c43d5b235e4933252a5c933cae71215` |
| Fix_part2 | `git reset --hard && git checkout error_6_NetworkOnMainThreadException && git checkout 7281145c3c43d5b235e4933252a5c933cae71215` |
| Porównanie_part1 | `git reset --hard && git checkout error_6_NetworkOnMainThreadException && git diff c8cdaf3e25e14b356b12c8bf06905300c4515b69..7281145c3c43d5b235e4933252a5c933cae71215` |
| Porównanie_part1_part2 | `git reset --hard && git checkout error_6_NetworkOnMainThreadException && git diff 7281145c3c43d5b235e4933252a5c933cae71215..eef956f1976f25f290cc918cacefc8d53c0f25e4` |

### ResourcesNotFoundException
| |Komenda       |
| :------------- |:-------------|
| Błąd | `git checkout error_7_ResourcesNotFoundException && git checkout d47d57f19d2b5252594435d68a2d9c83c41dabb6` |
| Fix1 | `git reset --hard && git checkout error_7_ResourcesNotFoundException && git checkout 671e796c05924516158ecf705423b02aae60af28` |
| Fix2 | `git reset --hard && git checkout error_7_ResourcesNotFoundException && git checkout f58688b74c7361ccf099374dfeda2ab68d52d859` |
| Porównanie Fix1 | `git reset --hard && git checkout error_7_ResourcesNotFoundException && git diff d47d57f19d2b5252594435d68a2d9c83c41dabb6..671e796c05924516158ecf705423b02aae60af28` |
| Porównanie Fix2 | `git reset --hard && git checkout error_7_ResourcesNotFoundException && git diff d47d57f19d2b5252594435d68a2d9c83c41dabb6..f58688b74c7361ccf099374dfeda2ab68d52d859` |