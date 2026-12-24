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
**Expected:** Nine documents inserted. Total documents: 10.

## Q4. Verify V105 in MongoDB

```
db.vehicles.findOne({ vehicleId: "V105" })
```
In MongoDB Compass, use this filter:

```
{ vehicleId: "V105" }
```
**Expected:** V105 – Creta document is displayed.

---

# Section B – Read Operations and Filters

## Q5. Equality and inequality

```
db.vehicles.find({ category: { $eq: "SUV" } })

db.vehicles.find({ category: { $ne: "SUV" } })
```
**Expected counts:** 3 and 7.

## Q6. Greater than and greater than or equal to

```
db.vehicles.find({ dailyRate: { $gt: 2400 } })

db.vehicles.find({ dailyRate: { $gte: 2800 } })
```
**Expected counts:** 5 and 4.

## Q7. Less than and less than or equal to

```
db.vehicles.find({ availableUnits: { $lt: 3 } })

db.vehicles.find({ availableUnits: { $lte: 1 } })
```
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
**Expected count:** 3.

## Q15. Query nested specifications

```
db.vehicles.find({
    "specifications.seats": { $gte: 7 },
    "specifications.transmission": "Automatic"
})
```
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