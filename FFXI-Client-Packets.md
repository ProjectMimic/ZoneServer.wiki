### Incoming Client Packets
| ID  | HEX | Category | Description |
|-----|-----|----------|-------------|
| 5   | 5   | Administrative | Delay Client Send Rate |
| 6   | 6   | Administrative | Triggers Client to Send Batches of Unknown Coordinates (Packet 0x01F) Every Second for 1.5 Minutes |
| 8   | 8   | Player | List of Zones Visited |
| 9   | 9   | Messaging | Standard Message |
| 10  | A   | System | Zone In |
| 11  | B   | System | Server IP |
| 13  | D   | Character | Character Update From Other Players |
| 14  | E   | Entities | Mob and NPC Update |
| 17  | 11  | Unknown |             |
| 18  | 12  | Unknown |             |
| 19  | 13  | Administrative | GM Command Help |
| 20  | 14  | Unknown |             |
| 22  | 16  | Equip Set | Add to Equip Set |
| 23  | 17  | Messaging | Chat Message |
| 27  | 1B  | Player | Player Character Jobs |
| 28  | 1C  | Inventory | Inventory Sizes |
| 29  | 1D  | Inventory | Inventory Finish |
| 30  | 1E  | Inventory | Inventory Modify |
| 31  | 1F  | Inventory | Inventory Assign |
| 32  | 20  | Inventory | Inventory Item |
| 33  | 21  | Trade | Trade Request Other Player |
| 34  | 22  | Trade | Trade Action |
| 35  | 23  | Trade | Trade Update |
| 36  | 24  | Unknown |             |
| 37  | 25  | Trade | Trade Item Accepted |
| 38  | 26  | Unknown | PVLV lists this as "Count to 80", but the client handler shows it copying data from the packet and looping |
| 39  | 27  | Messaging | Name Message |
| 40  | 28  | Entity | Action (Attack, Cast Spell, Use Ability, Etc) |
| 41  | 29  | Messaging | Basic Message |
| 42  | 2A  | Messaging | Special Message |
| 43  | 2B  | Unknown |             |
| 44  | 2C  | Unknown |             |
| 45  | 2D  | Messaging | Message Debug? (Used in DSP for exp chain and merit points messages) |
| 46  | 2E  | Player | Mog House Menu |
| 47  | 2F  | Player | Chocobo Digging ??? (likely this does other things as well) |
| 48  | 30  | Synthesis | Start Synth |
| 49  | 31  | Synthesis | Synth Suggestions |
| 50  | 32  | Events | Handle Event (NPC Interaction) |
| 51  | 33  | Events | Handle Event with String Params |
| 52  | 34  | Events | Handle Event With Params |
| 54  | 36  | Messaging | Text Message (From MessageID) |
| 55  | 37  | Player | Character Update |
| 56  | 38  | Animation | Entity Animation (using 4 character animation name i.e. 'kesu') |
| 57  | 39  | Animation | Entity Visual (PVLV notes this as "Environmental Animation") |
| 58  | 3A  | Animation | Independent Animations (can trigger any animation available by id and category) |
| 59  | 3B  | Unknown |             |
| 60  | 3C  | Shops | Shop Item List |
| 61  | 3D  | Shops | Appraise Item |
| 62  | 3E  | Shops | Shop Menu |
| 63  | 3F  | Shops | Shop Purchase |
| 64  | 40  | Unknown |             |
| 65  | 41  | Blacklist | Blacklist Listings |
| 66  | 42  | Blacklist | Blacklist Administration |
| 67  | 43  | Messaging | Caught Monster via Fishing (Possible this has other purposes as a message packet) |
| 68  | 44  | Player | Additional Job Information (Blu spells, Pup attachments) |
| 71  | 47  | System | Translation Response |
| 72  | 48  | Linkshell | Linkshell Concierge List |
| 73  | 49  | Unknown |             |
| 75  | 4B  | Delivery Box | Delivery Box Actions |
| 76  | 4C  | Auction House | Auction House Actions |
| 77  | 4D  | System | (Info Request) Server Message / Fish Ranking Results Listings (so far) |
| 79  | 4F  | System | Downloading Data |
| 80  | 50  | Player | Equip Item |
| 81  | 51  | Player | Character Appearance |
| 82  | 52  | System | Release Packet |
| 83  | 53  | Messaging | System Message (by message ID) |
| 84  | 54  | Unknown |             |
| 85  | 55  | Player | Key Items List |
| 86  | 56  | Player | Quest and Mission Log |
| 87  | 57  | System | Weather Change Data |
| 88  | 58  | Player | Lock On |
| 89  | 59  | System | World Pass |
| 90  | 5A  | Player | Emote |
| 91  | 5B  | Entity | Position (PVLV Call this Spawn, but it has a lot more functionality) |
| 92  | 5C  | Events | Event Update |
| 93  | 5D  | Events | Event Update with String Data |
| 94  | 5E  | System | Campaign/Besieged Map |
| 95  | 5F  | System | Change Music |
| 96  | 60  | Unknown |             |
| 97  | 61  | Player | Character Stats |
| 98  | 62  | Player | Character Skills |
| 99  | 63  | Player | Character Merits (PVLV Calls this Set Update) |
| 101 | 65  | Entity | Position (PVLV Calls this Char Position, but it calls same method as 0x5B, with exception of setting a variable beforehand) |
| 103 | 67  | Character | Character "Sync" Packet |
| 104 | 68  | Pet | Pet "Sync" Packet (Both this and 0x67 use the exact same packet handler.  Only difference in functionality is the flags cause branching logic) |
| 105 | 69  | Unknown | Seems to copy memory directly from packet to a specified location (testing random values fruitless thus far) |
| 111 | 6F  | Synthesis | Synthesis Message |
| 112 | 70  | Synthesis | Synthesis Results Message |
| 113 | 71  | System | Campaign Map |
| 114 | 72  | Unknown | Appears to be RoE related |
| 115 | 73  | Unknown | Copies memory |
| 116 | 74  | Unknown | Copies memory |
| 117 | 75  | Unity | "Unity Start" according to PVLV |
| 118 | 76  | Party | Member Buffs |
| 119 | 77  | Unknown | Copies 128 bytes from packet byte 8 onward if byte 4 & 1 |
| 120 | 78  | Proposal | Start Proposal |
| 121 | 79  | Proposal | Update Proposal |
| 129 | 81  | Fishing | Original Fish Bite Info Packet (Possibly still used by goldfish scooping) |
| 130 | 82  | Guild Shop | Guild Menu Buy Update |
| 131 | 83  | Guild Shop | Guild Menu Buy |
| 132 | 84  | Guild Shop | Guild Menu Sell Update |
| 133 | 85  | Guild Shop | Guild Menu Sell |
| 134 | 86  | Guild Shop | Guild Menu |
| 140 | 8C  | Merits | Merit Points Categories |
| 141 | 8D  | Job Points | Job Points Listing |
| 150 | 96  | Unknown | Calls Mystery Packet Handler |
| 151 | 97  | Unknown | Calls Mystery Packet Handler |
| 152 | 98  | Unknown | Calls Mystery Packet Handler |
| 153 | 99  | Unknown | Calls Mystery Packet Handler |
| 154 | 9A  | Unknown | Calls Mystery Packet Handler |
| 155 | 9B  | Unknown | Calls Mystery Packet Handler |
| 156 | 9C  | Unknown | Calls Mystery Packet Handler |
| 157 | 9D  | Unknown | Calls Mystery Packet Handler |
| 158 | 9E  | Unknown | Calls Mystery Packet Handler |
| 160 | A0  | Party | Party Map Location |
| 170 | AA  | Player | Player Spell List |
| 171 | AB  | Unknown |             |
| 172 | AC  | Player | Player Ability List |
| 173 | AD  | Unknown |             |
| 174 | AE  | Player | Mount List |
| 180 | B4  | System | Menu Configuration (new adventurer/mentor status/auto-target/etc) |
| 181 | B5  | Help Desk | Help Desk Configuration (includes open counts and repositioning time) |
| 182 | B6  | Help Desk | GM Help Desk Message |
| 183 | B7  | Unknown |             |
| 191 | BF  | Instances | Reservation Response |
| 200 | C8  | Party | Define Party |
| 201 | C9  |          |             |
| 202 | CA  |          |             |
| 204 | CC  |          |             |
| 210 | D2  |          |             |
| 211 | D3  |          |             |
| 220 | DC  |          |             |
| 221 | DD  |          |             |
| 222 | DE  |          |             |
| 223 | DF  |          |             |
| 224 | E0  |          |             |
| 225 | E1  |          |             |
| 226 | E2  |          |             |
| 230 | E6  |          |             |
| 244 | F4  |          |             |
| 245 | F5  |          |             |
| 246 | F6  |          |             |
| 249 | F9  |          |             |
| 250 | FA  |          |             |
| 261 | 105 |          |             |
| 262 | 106 | Bazaar | Bazaar Purchase |
| 263 | 107 | Bazaar | Bazaar Close |
| 264 | 108 | Bazaar | Bazaar Check |
| 265 | 109 | Bazaar | Bazaar Confirmation (For Other Customers) |
| 266 | 10A | Bazaar | Bazaar Confirmation (For Seller) |
| 270 | 10E |          |             |
| 271 | 10F |          |             |
| 272 | 110 |          |             |
| 273 | 111 |          |             |
| 274 | 112 |          |             |
| 275 | 113 |          |             |
| 277 | 115 |          |             |
| 278 | 116 |          |             |
| 279 | 117 |          |             |
| 280 | 118 |          |             |
| 281 | 119 |          |             |
| 282 | 11A |          |             |
| 283 | 11B |          |             |
| 284 | 11C |          |             |
| 285 | 11D |          |             |
| 286 | 11E |          |             |

### Outgoing Client Packets
| ID  | HEX | Category | Description |
|-----|-----|----------|-------------|
| 5   | 5   |          |             |
| 6   | 6   |          |             |
| 8   | 8   |          |             |
| 9   | 9   |          |             |
| 10  | A   |          |             |
| 11  | B   |          |             |
| 13  | D   |          |             |
| 14  | E   |          |             |
| 17  | 11  |          |             |
| 18  | 12  |          |             |
| 19  | 13  |          |             |
| 20  | 14  |          |             |
| 22  | 16  |          |             |
| 23  | 17  |          |             |
| 27  | 1B  |          |             |
| 28  | 1C  |          |             |
| 29  | 1D  |          |             |
| 30  | 1E  |          |             |
| 31  | 1F  |          |             |
| 32  | 20  |          |             |
| 33  | 21  |          |             |
| 34  | 22  |          |             |
| 35  | 23  |          |             |
| 36  | 24  |          |             |
| 37  | 25  |          |             |
| 38  | 26  |          |             |
| 39  | 27  |          |             |
| 40  | 28  |          |             |
| 41  | 29  |          |             |
| 42  | 2A  |          |             |
| 43  | 2B  |          |             |
| 44  | 2C  |          |             |
| 45  | 2D  |          |             |
| 46  | 2E  |          |             |
| 47  | 2F  |          |             |
| 48  | 30  |          |             |
| 49  | 31  |          |             |
| 50  | 32  |          |             |
| 51  | 33  |          |             |
| 52  | 34  |          |             |
| 54  | 36  |          |             |
| 55  | 37  |          |             |
| 56  | 38  |          |             |
| 57  | 39  |          |             |
| 58  | 3A  |          |             |
| 59  | 3B  |          |             |
| 60  | 3C  |          |             |
| 61  | 3D  |          |             |
| 62  | 3E  |          |             |
| 63  | 3F  |          |             |
| 64  | 40  |          |             |
| 65  | 41  |          |             |
| 66  | 42  |          |             |
| 67  | 43  |          |             |
| 68  | 44  |          |             |
| 71  | 47  |          |             |
| 72  | 48  |          |             |
| 73  | 49  |          |             |
| 75  | 4B  |          |             |
| 76  | 4C  |          |             |
| 77  | 4D  |          |             |
| 79  | 4F  |          |             |
| 80  | 50  |          |             |
| 81  | 51  |          |             |
| 82  | 52  |          |             |
| 83  | 53  |          |             |
| 84  | 54  |          |             |
| 85  | 55  |          |             |
| 86  | 56  |          |             |
| 87  | 57  |          |             |
| 88  | 58  |          |             |
| 89  | 59  |          |             |
| 90  | 5A  |          |             |
| 91  | 5B  |          |             |
| 92  | 5C  |          |             |
| 93  | 5D  |          |             |
| 94  | 5E  |          |             |
| 95  | 5F  |          |             |
| 96  | 60  |          |             |
| 97  | 61  |          |             |
| 98  | 62  |          |             |
| 99  | 63  |          |             |
| 101 | 65  |          |             |
| 103 | 67  |          |             |
| 104 | 68  |          |             |
| 105 | 69  |          |             |
| 111 | 6F  |          |             |
| 112 | 70  |          |             |
| 113 | 71  |          |             |
| 114 | 72  |          |             |
| 115 | 73  |          |             |
| 116 | 74  |          |             |
| 117 | 75  |          |             |
| 118 | 76  |          |             |
| 119 | 77  |          |             |
| 120 | 78  |          |             |
| 121 | 79  |          |             |
| 129 | 81  |          |             |
| 130 | 82  |          |             |
| 131 | 83  |          |             |
| 132 | 84  |          |             |
| 133 | 85  |          |             |
| 134 | 86  |          |             |
| 140 | 8C  |          |             |
| 141 | 8D  |          |             |
| 150 | 96  |          |             |
| 151 | 97  |          |             |
| 152 | 98  |          |             |
| 153 | 99  |          |             |
| 154 | 9A  |          |             |
| 155 | 9B  |          |             |
| 156 | 9C  |          |             |
| 157 | 9D  |          |             |
| 158 | 9E  |          |             |
| 160 | A0  |          |             |
| 170 | AA  |          |             |
| 171 | AB  |          |             |
| 172 | AC  |          |             |
| 173 | AD  |          |             |
| 174 | AE  |          |             |
| 180 | B4  |          |             |
| 181 | B5  |          |             |
| 182 | B6  |          |             |
| 183 | B7  |          |             |
| 191 | BF  |          |             |
| 200 | C8  |          |             |
| 201 | C9  |          |             |
| 202 | CA  |          |             |
| 204 | CC  |          |             |
| 210 | D2  |          |             |
| 211 | D3  |          |             |
| 220 | DC  |          |             |
| 221 | DD  |          |             |
| 222 | DE  |          |             |
| 223 | DF  |          |             |
| 224 | E0  |          |             |
| 225 | E1  |          |             |
| 226 | E2  |          |             |
| 230 | E6  |          |             |
| 244 | F4  |          |             |
| 245 | F5  |          |             |
| 246 | F6  |          |             |
| 249 | F9  |          |             |
| 250 | FA  |          |             |
| 261 | 105 |          |             |
| 262 | 106 |          |             |
| 263 | 107 |          |             |
| 264 | 108 |          |             |
| 265 | 109 |          |             |
| 266 | 10A |          |             |
| 270 | 10E |          |             |
| 271 | 10F |          |             |
| 272 | 110 |          |             |
| 273 | 111 |          |             |
| 274 | 112 |          |             |
| 275 | 113 |          |             |
| 277 | 115 |          |             |
| 278 | 116 |          |             |
| 279 | 117 |          |             |
| 280 | 118 |          |             |
| 281 | 119 |          |             |
| 282 | 11A |          |             |
| 283 | 11B |          |             |
| 284 | 11C |          |             |
| 285 | 11D |          |             |
| 286 | 11E |          |             |
