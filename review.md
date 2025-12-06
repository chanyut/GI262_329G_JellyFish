# รีวิวโครงการ (Review) - แมงกระพรุน

## Summary (สรุป)

wave-based shooter game ที่พัฒนาด้วย Unity และ C#. เกมมีระบบ player movement, shooting mechanism, enemy spawning พร้อม level scaling, stat system และระบบ level-up. โครงการสามารถเล่นได้และมีโครงสร้างพื้นฐานค่อนข้างดี แต่มีจุดบางอย่างที่สามารถปรับปรุงได้ในด้าน error handling, data structure efficiency และการจัดการ state.

## Code Quality Review

### ความถูกต้อง (Correctness)

**ปัญหาที่พบ:**

**Incorrect Loop Pattern in Enemy Spawner**

- **File:** `Assets/Asset/Script/EnemySpawner.cs`
- **Location:** `line 161-173` (method `GetSpawnPosition()`)
- **Snippet:**

```csharp
int safety = 0;
while (Vector2.Distance(result, player.position) < minDistanceFromPlayer && safety < 30)
{
    float x = Random.Range(b.min.x + innerMargin, b.max.x - innerMargin);
    float y = Random.Range(b.min.y + innerMargin, b.max.y - innerMargin);
    result = new Vector2(x, y);
    safety++;
}
```

- **Issue:** อัลกอริธึมนี้ใช้ safety counter ทั่วไป แต่หากขอบเขต (bounds) เล็กมากหรือ `minDistanceFromPlayer` ใหญ่เกินไป อาจติดลูปจนกว่า safety จะถึง 30 ก่อน หรือคืนค่า spawn position ที่ไม่ปลอดภัย
- **Recommendation:** พิจารณาใช้ random sampling หรือ spatial techniques เช่น grid-based spawning สำหรับประสิทธิภาพที่ดีขึ้น

**Typo in Class Name**

- **File:** `Assets/Asset/Script/EnemyLifeHool.cs`
- **Location:** `line 1` (class definition)
- **Issue:** ชื่อ class คือ `EnemyLifeHook` แต่ชื่อไฟล์คือ `EnemyLifeHool.cs`
- **Recommendation:** เปลี่ยนชื่อไฟล์เป็น `EnemyLifeHook.cs` เพื่อให้สอดคล้องกับ naming convention

### โครงสร้าง (Structure) และ Separation of Concerns

**จุดที่ดี:**

- Code ถูกแยกออกเป็น scripts แยกกันตามความรับผิดชอบ (PlayerController, EnemyController, StatSystem, etc.)
- ใช้ MonoBehaviour ได้เหมาะสม และมี Awake, Start, Update lifecycle methods ที่ชัดเจน

**พื้นที่ปรับปรุง:**

- `StatSystem.cs` มีรับผิดชอบมากมาย (health management, XP/leveling, death handling) -> อาจพิจารณาแยก death logic ออกไปเป็น component ต่างหาก
- `EnemySpawner.cs` มี hardcoded logic มากสำหรับ scaling ที่อาจขยายได้ยาก -> ควรพิจารณา ScriptableObject config เพื่อ reusability

### ความอ่านง่าย (Readability)

**จุดที่ดี:**

- Naming conventions ชัดเจน (e.g., `moveInput`, `spawnRadius`, `enemiesAlive`)
- ใช้ `[Header()]` attributes ใน Inspector ได้ดี
- Comments มีจุดสำคัญเช่น "Enemy Level Scaling" และ "Wave Settings"

**พื้นที่ปรับปรุง:**

- Comments ในหลายไฟล์ค่อนข้างน้อย -> ควรเพิ่มเพื่ออธิบาย complex logic เช่น enemy scaling formula
- Enum `StatType` ใน `LevelUpManager.cs` ใช้ได้ดี แต่ hardcoded value ใน `ApplyUpgrade()` อาจทำให้ยากต่อการ maintain

## Data Structure Analysis (การวิเคราะห์การใช้ Data Structures)

### โครงสร้างที่ใช้:

1. **List<T> ใน LevelUpManager.cs**

   - **Usage:** `List<UpgradeDefinition> allUpgrades` และ `List<int> available`
   - **Assessment:**
     - ✅ **เหมาะสม** สำหรับเก็บ upgrades ที่จำนวนจำกัด และต้อง iterate/random access
     - `available.RemoveAt(listIndex)` ใช้ได้ดี สำหรับการลบ random element (efficiency O(n) ที่ยอมรับได้ สำหรับ small lists)

2. **Array ใน PlayerController.cs และอื่นๆ**

   - **Usage:** `Keyboard.current`, `Mouse.current` เป็นเซ็นเซอร์ singleton
   - **Assessment:** ✅ **ถูกต้อง** สำหรับการเข้าถึง input state

3. **Direct Object References แทนที่จะใช้ Collections**
   - **Usage:** `StatSystem stats`, `Transform target`, `Rigidbody2D rb`
   - **Assessment:** ✅ **ทำให้ code ง่าย** สำหรับ 1-to-1 relationships แต่ `EnemySpawner` ไม่ได้ keep track ของ spawned enemies ด้วย List/Dictionary
   - **Observation:** `EnemySpawner` ใช้ counter (`enemiesAlive`, `enemiesSpawned`) แทนที่จะใช้ `List<GameObject>` หรือ `HashSet<Enemy>` -> ทำให้ยากต่อการ debug หรือ query enemies

### ประเมินความเหมาะสม:

- **Overall:** Data structures ใช้ได้พอสมควร สำหรับ prototype/academic project
- **Complexity:** ไม่มี advanced structures เช่น Tree, Graph, Queue, Stack ที่ใช้ -> โอกาสสำหรับ learning เพิ่มเติม
- **Efficiency:** ระบบ wave-based ไม่ complex ตามที่คาดว่า การเลือก List/counter ก็ได้ผลสำหรับ scale นี้ แต่ `LevelUpManager` สามารถใช้ `Dictionary<string, UpgradeDefinition>` แทน List เพื่อ O(1) lookup ด้วย id ได้

## ข้อเสนอแนะเพิ่มเติม

### ด้านการดีไซน์ (Design)

1. **Magic Numbers:** มีค่า hardcoded มากมายเช่น `2f`, `0.2f`, `1.3f` ใน `StatSystem.cs` -> ควรสร้าง config class หรือ ScriptableObject
2. **GameObject.Find...** ใช้ `GameObject.FindWithTag()` และ `FindFirstObjectByType<>()` หลายครั้ง -> O(n) cost แต่ละครั้ง -> พิจารณา Singleton pattern หรือ service locator
3. **Tight Coupling:** Component ต่างๆ หา references ด้วย `GetComponent` หรือ FindWithTag -> tight coupling -> พิจารณา event system

### ด้าน Performance

1. Wave spawning logic ใช้ `Instantiate()` ในลูป ซ้ำๆ -> ถ้าเกม scale ขึ้น ควรพิจารณา Object Pooling
2. ไม่มี culling หรือ spatial partitioning สำหรับ collision checks

### ด้าน Features

1. ยังไม่มี Advanced Data Structures (Queue, Stack, Tree, LinkedList) ที่ใช้ -> โอกาสศึกษาเพิ่มเติม
2. Wave system ค่อนข้างง่าย -> สามารถพัฒนา difficulty curve, boss waves, special modifiers เป็นต้น
