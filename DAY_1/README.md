# FleetGo – MongoDB Practical Assignment
**Name:** Yazhini R
**Database:** `fleetgo_rental`
**Collection:** `vehicles`
**MongoDB Shell:** mongosh 2.14.4

## Project Overview
This assignment demonstrates MongoDB CRUD operations using a FleetGo vehicle rental database.

The practical covers:

- Database and collection creation
- Document insertion
- Read operations and query operators
- Embedded documents and arrays
- Projection, sorting and pagination
- Update, replacement and upsert
- Delete operations and final verification

---

# Section A – Database Creation and Insertion

## Q1. Create database and collection

```
show dbs
use fleetgo_rental
db.createCollection("vehicles")
show collections
```
<img width="1917" height="947" alt="Screenshot 2026-12-24 170428" src="https://github.com/user-attachments/assets/45990e02-41ac-417a-8c32-7d51c0562b12" />

**Expected:** Database `fleetgo_rental` and collection `vehicles` are created.

## Q2. Insert V101 using insertOne()

```
db.vehicles.insertOne({
    vehicleId: "V101",
    name: "Swift",
    category: "Hatchback",
    dailyRate: 1400,
    availableUnits: 6,
    active: true,
    branch: {
        code: "CHN-01",
        city: "Chennai"
    },
    specifications: {
        seats: 5,
        fuel: "Petrol",
        transmission: "Manual"
    },
    tags: ["budget", "city"],
    pickupSlots: [
        { shift: "Morning", units: 4 },
        { shift: "Evening", units: 2 }
    ],
    insuranceIncluded: true,
    createdAt: ISODate("2026-12-01T00:00:00Z")
})

db.vehicles.findOne({ vehicleId: "V101" })
```
<img width="1916" height="1077" alt="Screenshot 2026-12-24 170528" src="https://github.com/user-attachments/assets/11eb40e7-2655-4d3f-b22c-c33c9f7b3c3a" />
<img width="1918" height="856" alt="Screenshot 2026-12-24 170554" src="https://github.com/user-attachments/assets/aa8444dd-3709-4ceb-a356-c87a278a75a0" />

**Expected:** One document inserted successfully.

## Q3. Insert V102 to V110 using insertMany()

```
db.vehicles.insertMany([
    {
        vehicleId: "V102",
        name: "Baleno",
        category: "Hatchback",
        dailyRate: 1600,
        availableUnits: 4,
        active: true,
        branch: { code: "CBE-01", city: "Coimbatore" },
        specifications: { seats: 5, fuel: "Petrol", transmission: "Automatic" },
        tags: ["budget", "city"],
        pickupSlots: [
            { shift: "Morning", units: 0 },
            { shift: "Evening", units: 4 }
        ],
        insuranceIncluded: true,
        createdAt: ISODate("2026-12-01T00:00:00Z")
    },
    {
        vehicleId: "V103",
        name: "City",
        category: "Sedan",
        dailyRate: 2200,
        availableUnits: 3,
        active: true,
        branch: { code: "CHN-01", city: "Chennai" },
        specifications: { seats: 5, fuel: "Petrol", transmission: "Manual" },
        tags: ["business", "city"],
        pickupSlots: [
            { shift: "Morning", units: 2 },
            { shift: "Evening", units: 1 }
        ],
        createdAt: ISODate("2026-12-01T00:00:00Z")
    },
    {
        vehicleId: "V104",
        name: "Verna",
        category: "Sedan",
        dailyRate: 2400,
        availableUnits: 0,
        active: false,
        branch: { code: "BLR-01", city: "Bengaluru" },
        specifications: { seats: 5, fuel: "Petrol", transmission: "Automatic" },
        tags: ["business", "premium"],
        pickupSlots: [
            { shift: "Morning", units: 0 },
            { shift: "Evening", units: 0 }
        ],
        insuranceIncluded: false,
        createdAt: ISODate("2026-12-01T00:00:00Z")
    },
    {
        vehicleId: "V105",
        name: "Creta",
        category: "SUV",
        dailyRate: 2800,
        availableUnits: 5,
        active: true,
        branch: { code: "CBE-01", city: "Coimbatore" },
        specifications: { seats: 5, fuel: "Diesel", transmission: "Automatic" },
        tags: ["family", "premium"],
        pickupSlots: [
            { shift: "Morning", units: 3 },
            { shift: "Evening", units: 2 }
        ],
        insuranceIncluded: true,
        createdAt: ISODate("2026-12-01T00:00:00Z")
    },
    {
        vehicleId: "V106",
        name: "Seltos",
        category: "SUV",
        dailyRate: 2800,
        availableUnits: 2,
        active: true,
        branch: { code: "CHN-01", city: "Chennai" },
        specifications: { seats: 5, fuel: "Diesel", transmission: "Manual" },
        tags: ["family", "business"],
        pickupSlots: [
            { shift: "Morning", units: 0 },
            { shift: "Evening", units: 2 }
        ],
        insuranceIncluded: true,
        createdAt: ISODate("2026-12-01T00:00:00Z")
    },
    {
        vehicleId: "V107",
        name: "Innova",
        category: "Van",
        dailyRate: 3800,
        availableUnits: 4,
        active: true,
        branch: { code: "BLR-01", city: "Bengaluru" },
        specifications: { seats: 7, fuel: "Diesel", transmission: "Automatic" },
        tags: ["family", "airport"],
        pickupSlots: [
            { shift: "Morning", units: 2 },
            { shift: "Evening", units: 2 }
        ],
        insuranceIncluded: true,
        createdAt: ISODate("2026-12-01T00:00:00Z")
    },
    {
        vehicleId: "V108",
        name: "Ertiga",
        category: "Van",
        dailyRate: 2600,
        availableUnits: 1,
        active: true,
        branch: { code: "CBE-01", city: "Coimbatore" },
        specifications: { seats: 7, fuel: "Petrol", transmission: "Manual" },
        tags: ["family", "budget"],
        pickupSlots: [
            { shift: "Morning", units: 1 },
            { shift: "Evening", units: 0 }
        ],
        createdAt: ISODate("2026-12-01T00:00:00Z")
    },
    {
        vehicleId: "V109",
        name: "Nexon EV",
        category: "SUV",
        dailyRate: 3000,
        availableUnits: 3,
        active: true,
        branch: { code: "BLR-01", city: "Bengaluru" },
        specifications: { seats: 5, fuel: "Electric", transmission: "Automatic" },
        tags: ["eco", "premium"],
        pickupSlots: [
            { shift: "Morning", units: 2 },
            { shift: "Evening", units: 1 }
        ],
        insuranceIncluded: true,
        createdAt: ISODate("2026-12-01T00:00:00Z")
    },
    {
        vehicleId: "V110",
        name: "Tiago EV",
        category: "Hatchback",
        dailyRate: 1800,
        availableUnits: 0,
        active: false,
        branch: { code: "CHN-01", city: "Chennai" },
        specifications: { seats: 5, fuel: "Electric", transmission: "Automatic" },
        tags: ["eco", "budget"],
        pickupSlots: [
            { shift: "Morning", units: 0 },
            { shift: "Evening", units: 0 }
        ],
        createdAt: ISODate("2026-12-01T00:00:00Z")
    }
])

db.vehicles.countDocuments()
db.vehicles.find().pretty()
```
<img width="1913" height="1077" alt="Screenshot 2026-12-24 170800" src="https://github.com/user-attachments/assets/9eb648d8-3f2c-4ba9-97db-598f7f271f2b" />
<img width="1918" height="1077" alt="Screenshot 2026-12-24 170819" src="https://github.com/user-attachments/assets/93f6e165-a5f8-4887-bae6-1a85cc0b498f" />
<img width="1918" height="1078" alt="Screenshot 2026-12-24 170829" src="https://github.com/user-attachments/assets/1bec3b73-e40e-4f50-bec6-f7716cef2ac6" />
<img width="1918" height="1077" alt="Screenshot 2026-12-24 170837" src="https://github.com/user-attachments/assets/3c5d0502-90e0-4495-963d-9b422e0a6455" />
<img width="1918" height="1078" alt="Screenshot 2026-12-24 170854" src="https://github.com/user-attachments/assets/9dce9c79-b5a6-4929-a8a5-a6cb5d0420aa" />
<img width="1907" height="1076" alt="Screenshot 2026-12-24 170903" src="https://github.com/user-attachments/assets/bac2bc85-28ba-4019-bc98-476c859d184b" />
<img width="1830" height="1078" alt="Screenshot 2026-12-24 170911" src="https://github.com/user-attachments/assets/91b6ab8a-2ad6-45a3-bd98-1686aceaac21" />
<img width="1918" height="1077" alt="Screenshot 2026-12-24 170918" src="https://github.com/user-attachments/assets/a216352a-856d-4751-90e6-d766ecaee2e1" />
<img width="1912" height="1022" alt="Screenshot 2026-12-24 170932" src="https://github.com/user-attachments/assets/7a4c0278-372e-4836-afa7-1adad29865ec" />
<img width="1918" height="1078" alt="Screenshot 2026-12-24 170941" src="https://github.com/user-attachments/assets/6bc9fa01-b990-43e2-b928-0980e59b11b3" />
<img width="1917" height="1078" alt="Screenshot 2026-12-24 170949" src="https://github.com/user-attachments/assets/6c681f85-c738-4569-b764-38066942cf38" />
<img width="1918" height="1078" alt="Screenshot 2026-12-24 171014" src="https://github.com/user-attachments/assets/9383a453-b4a6-4a2b-8516-1123b1abda91" />
<img width="1918" height="1078" alt="Screenshot 2026-12-24 171024" src="https://github.com/user-attachments/assets/09318989-65b5-42bc-861d-ce6404539394" />
<img width="1918" height="1078" alt="Screenshot 2026-12-24 171030" src="https://github.com/user-attachments/assets/7a68116f-e77c-47a9-b5bc-edbb3b1bb95c" />
<img width="1918" height="540" alt="Screenshot 2026-12-24 171044" src="https://github.com/user-attachments/assets/f01b49a1-3597-4bfb-af60-c7627d6dc39e" />

**Expected:** Nine documents inserted. Total documents: 10.


## Q4. Verify V105 in MongoDB

```
db.vehicles.findOne({ vehicleId: "V105" })
```
In MongoDB Compass, use this filter:

```
{ vehicleId: "V105" }
```

<img width="1833" height="560" alt="Screenshot 2026-12-24 171141" src="https://github.com/user-attachments/assets/c38978ab-a7b0-4ed7-9526-f731c143bfb5" />
<img width="1892" height="1050" alt="Screenshot 2026-12-24 171211" src="https://github.com/user-attachments/assets/c11b50aa-f981-4d9f-ba3c-94cf83dfe011" />


**Expected:** V105 – Creta document is displayed.

---

# Section B – Read Operations and Filters

## Q5. Equality and inequality

```
db.vehicles.find({ category: { $eq: "SUV" } })


db.vehicles.find({ category: { $ne: "SUV" } })
```
<img width="1902" height="972" alt="Screenshot 2026-12-24 172913" src="https://github.com/user-attachments/assets/be3cb0da-b239-4010-8a27-57922bc8dfaf" />
<img width="1902" height="1078" alt="Screenshot 2026-12-24 172928" src="https://github.com/user-attachments/assets/319b4e69-028d-4bb0-afbd-b2cfd3807db6" />
<img width="1918" height="1078" alt="Screenshot 2026-12-24 172951" src="https://github.com/user-attachments/assets/56b62760-1387-4400-a411-5c43438ffb3a" />

**Expected counts:** 3 and 7.

## Q6. Greater than and greater than or equal to

```
db.vehicles.find({ dailyRate: { $gt: 2400 } })

db.vehicles.find({ dailyRate: { $gte: 2800 } })
```
<img width="1917" height="1077" alt="Screenshot 2026-12-24 173222" src="https://github.com/user-attachments/assets/07adc214-af8b-4abe-b351-24c6c4dc3a72" />
<img width="1918" height="575" alt="Screenshot 2026-12-24 173343" src="https://github.com/user-attachments/assets/a8114b0a-02ed-4b74-b1bf-40e92b5ff70e" />
<img width="1918" height="1078" alt="Screenshot 2026-12-24 173358" src="https://github.com/user-attachments/assets/4c81a3e4-7759-4931-ba0e-57b6b8481978" />

**Expected counts:** 5 and 4.

## Q7. Less than and less than or equal to

```
db.vehicles.find({ availableUnits: { $lt: 3 } })

db.vehicles.find({ availableUnits: { $lte: 1 } })
```

<img width="1912" height="1043" alt="Screenshot 2026-12-24 173659" src="https://github.com/user-attachments/assets/616ba50b-97e3-47af-899f-f78d12f8ca9e" />
<img width="1911" height="955" alt="Screenshot 2026-12-24 173750" src="https://github.com/user-attachments/assets/8042791d-d429-4c13-a21d-053671424d4c" />

**Expected counts:** 4 and 3.

## Q8. Range query using $gte and $lte

```
db.vehicles.find({
    dailyRate: {
        $gte: 1600,
        $lte: 2800
    }
})
```
<img width="1918" height="1077" alt="Screenshot 2026-12-24 175010" src="https://github.com/user-attachments/assets/0dbf7cfb-3cc3-4c1b-9fa9-bc5e7534faf3" />
<img width="1918" height="882" alt="Screenshot 2026-12-24 175027" src="https://github.com/user-attachments/assets/fdc5aaa9-dc46-42f0-94e9-608ceaabfd7f" />

**Expected count:** 6.

## Q9. Using $in and $nin

```
db.vehicles.find({
    category: { $in: ["Hatchback", "Sedan"] }
})

db.vehicles.find({
    category: { $nin: ["Hatchback", "Sedan"] }
})
```

<img width="1467" height="966" alt="Screenshot 2026-12-24 175309" src="https://github.com/user-attachments/assets/869595d4-089a-4caa-b86a-89ff00ec4da0" />
<img width="1918" height="937" alt="Screenshot 2026-12-24 175324" src="https://github.com/user-attachments/assets/39e19104-c4f2-4560-b370-4dd0c5391e83" />

**Expected counts:** 4 and 6.

## Q10. Using $and

```
db.vehicles.find({
    $and: [
        { active: true },
        { dailyRate: { $lte: 2800 } },
        { availableUnits: { $gte: 2 } }
    ]
})
```

<img width="662" height="1015" alt="Screenshot 2026-12-24 175627" src="https://github.com/user-attachments/assets/31d44ea1-77cd-4862-8f26-8f12cfaec071" />
<img width="955" height="887" alt="Screenshot 2026-12-24 175649" src="https://github.com/user-attachments/assets/918e523c-14b2-482d-a47c-1c9a94d5c265" />

**Expected count:** 5.

## Q11. Using $or

```
db.vehicles.find({
    $or: [
        { active: false },
        { dailyRate: { $lt: 1500 } }
    ]
})
```

<img width="1091" height="945" alt="Screenshot 2026-12-24 175753" src="https://github.com/user-attachments/assets/b00bc6c9-0e3a-45c5-804a-07461329842a" />

**Expected count:** 3.

## Q12. Using regular expressions

```
db.vehicles.find({
    name: { $regex: "^s", $options: "i" }
})

db.vehicles.find({
    name: { $regex: "EV$" }
})
```
<img width="915" height="667" alt="Screenshot 2026-12-24 175933" src="https://github.com/user-attachments/assets/396097c5-094d-480f-ab2e-a3f98c138c62" />
<img width="1021" height="647" alt="Screenshot 2026-12-24 175941" src="https://github.com/user-attachments/assets/b82e7705-7ccc-40e0-b841-9985b8d71054" />

**Expected counts:** 2 and 2.

## Q13. Checking field existence

```
db.vehicles.find({
    insuranceIncluded: { $exists: true }
})

db.vehicles.find({
    insuranceIncluded: { $exists: false }
})
```

<img width="951" height="1023" alt="Screenshot 2026-12-24 180124" src="https://github.com/user-attachments/assets/8a8ded80-634a-4e11-969d-529f810bbdec" />
<img width="915" height="692" alt="Screenshot 2026-12-24 180136" src="https://github.com/user-attachments/assets/205474e6-c3cc-49a6-86cd-ca4538a0874f" />
<img width="971" height="801" alt="Screenshot 2026-12-24 180157" src="https://github.com/user-attachments/assets/d94aa139-1844-4b93-a7f4-3a2d491a658a" />

**Expected counts:** 7 and 3.

---

# Section C – Embedded Documents and Arrays

## Q14. Query nested branch city

```
db.vehicles.find(
    { "branch.city": "Chennai" },
    { vehicleId: 1, name: 1, branch: 1, _id: 0 }
)
```

<img width="786" height="651" alt="Screenshot 2026-12-24 181138" src="https://github.com/user-attachments/assets/94592796-bb94-4522-a056-15a2c5ad38da" />

**Expected count:** 3.

## Q15. Query nested specifications

```
db.vehicles.find({
    "specifications.seats": { $gte: 7 },
    "specifications.transmission": "Automatic"
})
```
<img width="1082" height="490" alt="Screenshot 2026-12-24 181257" src="https://github.com/user-attachments/assets/10e4f779-f5ac-40d6-bad0-d4ad763d0735" />

**Expected:** V107 – Innova.

## Q16. Find electric vehicles with available units

```
db.vehicles.find({
    "specifications.fuel": "Electric",
    availableUnits: { $gte: 1 }
}).sort({ dailyRate: 1 })
```


**Expected:** V109 – Nexon EV.

## Q17. Query arrays using direct match and $all

```
db.vehicles.find({ tags: "family" })

db.vehicles.find({
    tags: { $all: ["family", "premium"] }
})
```
**Expected counts:** 4 and 1.

## Q18. Query arrays using $in

```
db.vehicles.find({
    tags: { $in: ["eco", "budget", "airport"] }
})
```
**Expected count:** 6.

## Q19. Use $elemMatch for Morning pickup slots

```
db.vehicles.find({
    pickupSlots: {
        $elemMatch: {
            shift: "Morning",
            units: { $gte: 1 }
        }
    }
})
```
**Expected count:** 6.

## Q20. Use $elemMatch for Evening pickup slots

```
db.vehicles.find({
    pickupSlots: {
        $elemMatch: {
            shift: "Evening",
            units: { $gte: 2 }
        }
    }
})
```
**Expected count:** 5.

---

# Section D – Projection, Sorting and Pagination

## Q21. Display selected fields

```
db.vehicles.find(
    { active: true },
    { vehicleId: 1, name: 1, dailyRate: 1, _id: 0 }
)
```
**Expected count:** 8.

## Q22. Exclude selected fields

```
db.vehicles.find(
    {},
    { tags: 0, pickupSlots: 0 }
)
```
**Expected:** All 10 documents without tags and pickupSlots.

## Q23. Projection with nested fields

```
db.vehicles.find(
    { availableUnits: { $gte: 3 } },
    {
        name: 1,
        "branch.city": 1,
        "specifications.seats": 1,
        _id: 0
    }
)
```
**Expected count:** 5.

## Q24. Sort active vehicles by daily rate

```
db.vehicles.find({ active: true })
    .sort({ dailyRate: -1, vehicleId: 1 })
```
**Expected:** 8 active vehicles in descending daily-rate order.

## Q25. Display the three cheapest available active vehicles

```
db.vehicles.find(
    {
        active: true,
        availableUnits: { $gt: 0 }
    },
    {
        vehicleId: 1,
        name: 1,
        dailyRate: 1,
        availableUnits: 1,
        _id: 0
    }
).sort({ dailyRate: 1, vehicleId: 1 }).limit(3)
```
**Expected:** V101, V102 and V108.

## Q26. Pagination using skip() and limit()
**Page 1:**

```
db.vehicles.find({ active: true })
    .sort({ dailyRate: 1, vehicleId: 1 })
    .skip(0)
    .limit(3)
```
**Page 2:**

```
db.vehicles.find({ active: true })
    .sort({ dailyRate: 1, vehicleId: 1 })
    .skip(3)
    .limit(3)
```
**Expected:**

- Page 1: V101, V102, V103.
- Page 2: V108, V106, V105.

---

# Section E – Update, Replacement and Upsert

## Q27. Update individual fields using $set

```
db.vehicles.updateOne(
    { vehicleId: "V103" },
    { $set: { dailyRate: 2350 } }
)

db.vehicles.updateOne(
    { vehicleId: "V105" },
    { $set: { "specifications.transmission": "Manual" } }
)

db.vehicles.find({
    vehicleId: { $in: ["V103", "V105"] }
}).pretty()
```
**Expected:**

- V103 dailyRate becomes 2350.
- V105 transmission becomes Manual.

## Q28. Update multiple documents using updateMany()
**Preview Coimbatore vehicles:**

```
db.vehicles.find({ "branch.city": "Coimbatore" })
```
**Deactivate:**

```
db.vehicles.updateMany(
    { "branch.city": "Coimbatore" },
    { $set: { active: false } }
)
```
**Verify:**

```
db.vehicles.find({ "branch.city": "Coimbatore" })
```
**Reactivate:**

```
db.vehicles.updateMany(
    { "branch.city": "Coimbatore" },
    { $set: { active: true } }
)
```
**Final verification:**

```
db.vehicles.find({ "branch.city": "Coimbatore" })
```
**Expected:** Coimbatore vehicles are deactivated and then reactivated.

## Q29. Increment and decrement using $inc

```
db.vehicles.findOne(
    { vehicleId: "V101" },
    { vehicleId: 1, availableUnits: 1, pickupSlots: 1 }
)

db.vehicles.updateOne(
    { vehicleId: "V101" },
    { $inc: { availableUnits: 2 } }
)

db.vehicles.updateOne(
    {
        vehicleId: "V101",
        availableUnits: { $gte: 1 }
    },
    { $inc: { availableUnits: -1 } }
)

db.vehicles.findOne(
    { vehicleId: "V101" },
    { vehicleId: 1, availableUnits: 1, pickupSlots: 1 }
)
```
**Expected:** V101 availableUnits changes from 6 to 8 and then to 7. Pickup slots remain unchanged.

## Q30. Modify arrays and remove a field

```
db.vehicles.updateOne(
    { vehicleId: "V107" },
    { $push: { tags: "weekend" } }
)

db.vehicles.updateOne(
    { vehicleId: "V108" },
    { $pull: { tags: "budget" } }
)

db.vehicles.updateOne(
    { vehicleId: "V104" },
    { $unset: { insuranceIncluded: "" } }
)

db.vehicles.find({
    vehicleId: { $in: ["V107", "V108", "V104"] }
}).pretty()
```
**Expected:**

- V107 gets the weekend tag.
- V108 loses the budget tag.
- V104 loses the insuranceIncluded field.

## Q31. Replace a complete document using replaceOne()

```
db.vehicles.findOne({ vehicleId: "V110" })

db.vehicles.replaceOne(
    { vehicleId: "V110" },
    {
        vehicleId: "V110",
        name: "Tiago EV Plus",
        category: "Hatchback",
        dailyRate: 1950,
        availableUnits: 2,
        active: true,
        branch: {
            code: "CHN-01",
            city: "Chennai"
        },
        specifications: {
            seats: 5,
            fuel: "Electric",
            transmission: "Automatic"
        },
        tags: ["eco", "city"],
        pickupSlots: [
            { shift: "Morning", units: 1 },
            { shift: "Evening", units: 1 }
        ],
        createdAt: ISODate("2026-12-01T00:00:00Z")
    }
)

db.vehicles.findOne({ vehicleId: "V110" })
```
**Expected:** V110 is replaced with the new Tiago EV Plus document.

## Q32. Insert or update using upsert
**First upsert – insert V111:**

```
db.vehicles.updateOne(
    { vehicleId: "V111" },
    {
        $set: {
            name: "Aura",
            category: "Sedan",
            dailyRate: 1900,
            availableUnits: 2,
            active: true,
            branch: {
                code: "CBE-01",
                city: "Coimbatore"
            },
            specifications: {
                seats: 5,
                fuel: "Petrol",
                transmission: "Manual"
            },
            tags: ["budget", "city"],
            pickupSlots: [
                { shift: "Morning", units: 1 },
                { shift: "Evening", units: 1 }
            ],
            insuranceIncluded: true
        },
        $setOnInsert: {
            createdAt: new Date()
        }
    },
    { upsert: true }
)
```
**Second upsert – update V111:**

```
db.vehicles.updateOne(
    { vehicleId: "V111" },
    {
        $set: {
            name: "Aura",
            category: "Sedan",
            dailyRate: 2000,
            availableUnits: 2,
            active: true,
            branch: {
                code: "CBE-01",
                city: "Coimbatore"
            },
            specifications: {
                seats: 5,
                fuel: "Petrol",
                transmission: "Manual"
            },
            tags: ["budget", "city"],
            pickupSlots: [
                { shift: "Morning", units: 1 },
                { shift: "Evening", units: 1 }
            ],
            insuranceIncluded: true
        },
        $setOnInsert: {
            createdAt: new Date()
        }
    },
    { upsert: true }
)
```
**Verify:**

```
db.vehicles.findOne({ vehicleId: "V111" })
db.vehicles.countDocuments({ vehicleId: "V111" })
```
**Expected:** Only one V111 document exists, with dailyRate 2000.

---

# Section F – Delete Operations and Final Verification

## Q33. Delete one document using deleteOne()
**Preview:**

```
db.vehicles.findOne({ vehicleId: "V104" })
```
**Delete:**

```
db.vehicles.deleteOne({ vehicleId: "V104" })
```
**Verify:**

```
db.vehicles.findOne({ vehicleId: "V104" })
```
**Expected:** One document deleted. Verification returns null.

## Q34. Delete multiple documents using deleteMany()
**Preview:**

```
db.vehicles.find({
    vehicleId: { $in: ["V102", "V106"] }
})
```
**Delete:**

```
db.vehicles.deleteMany({
    vehicleId: { $in: ["V102", "V106"] }
})
```
**Verify:**

```
db.vehicles.find({
    vehicleId: { $in: ["V102", "V106"] }
})
```
**Expected:** Two documents deleted. No matching documents remain.

## Q35. Final collection verification
**Check total document count:**

```
db.vehicles.countDocuments()
```
**Verify the updated and retained vehicles:**

```
db.vehicles.find({
    vehicleId: {
        $in: ["V101", "V103", "V105", "V107", "V108", "V110", "V111"]
    }
}).pretty()
```
**Verify deleted vehicles:**

```
db.vehicles.find({
    vehicleId: {
        $in: ["V102", "V104", "V106"]
    }
})
```
**Display all remaining vehicles:**

```
db.vehicles.find().sort({ vehicleId: 1 }).pretty()
```
**Expected final count:** 8 documents.

### Final retained vehicle IDs

Vehicle ID | Vehicle Name

V101 | Swift

V103 | City

V105 | Creta

V107 | Innova

V108 | Ertiga

V109 | Nexon EV

V110 | Tiago EV Plus

V111 | Aura

### Final modifications

- V101 availableUnits: 7
- V103 dailyRate: 2350
- V105 transmission: Manual
- V107 tags include weekend
- V108 tags exclude budget
- V110 replaced with Tiago EV Plus
- V111 inserted and updated with dailyRate 2000
- V102, V104 and V106 deleted

---

# Final Result
Successfully completed the FleetGo MongoDB Practical Assignment covering all 35 questions.

The practical demonstrates database creation, insertion, querying, embedded documents, array operations, projection, sorting, pagination, updates, replacement, upsert, deletion and final verification.

**Final database:** `fleetgo_rental`
**Final collection:** `vehicles`
**Final document count:** 8

**Status:** All 35 questions completed.
