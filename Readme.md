Here are the **exact MySQL commands** to:

# ✅ Export MySQL DB from Localhost

# ✅ Import It Into a MySQL Docker Container

---

# ⭐ **STEP 1 — Export Localhost MySQL Database**

Run on your **host machine**:

```bash
mysqldump -u root -p your_db_name > backup.sql
```

It will ask for your MySQL password.

Replace:

* `root` → your username
* `your_db_name` → your local database name
* `backup.sql` → output file

---

# ⭐ **STEP 2 — Copy the Dump File Into Docker Container**

```bash
docker cp backup.sql mysql_container:/backup.sql
```

Replace:

* `mysql_container` → your MySQL container name
  Example: `techforge-mysql`

---

# ⭐ **STEP 3 — Import Database Inside Container**

Enter the container:

```bash
docker exec -it mysql_container bash
```

Then run:

```bash
mysql -u root -p your_db_name < /backup.sql
```

It will ask for the root password (same as your container’s MySQL root password).

---

# ⭐ **FULL WORKING EXAMPLE**

Assume:

* Local DB name → `techforge`
* Container name → `techforge-mysql`
* Username → `root`

### 1️⃣ Dump local DB

```bash
mysqldump -u root -p techforge > backup.sql
```

### 2️⃣ Copy into container

```bash
docker cp backup.sql techforge-mysql:/backup.sql
```

### 3️⃣ Import inside container

```bash
docker exec -it techforge-mysql bash
mysql -u root -p techforge < /backup.sql
```

---

# ⭐ Optional: Run Django Migrations (Inside Django Container)

```bash
docker exec -it techforge-django python manage.py migrate
```

---

If you want, I can write a **single combined script** to automate everything.
