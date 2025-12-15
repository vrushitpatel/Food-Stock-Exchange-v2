# Upgrade and Testing Guide

## Step 1: Backup Your Current Database (Important!)

```bash
# Make a backup of your database before upgrading
cp db.sqlite3 db.sqlite3.backup
```

## Step 2: Activate Virtual Environment

```bash
# On Windows:
myenv\Scripts\activate

# On macOS/Linux:
source myenv/bin/activate
```

## Step 3: Upgrade Django and Dependencies

```bash
# Uninstall old packages
pip uninstall Django psycopg2 -y

# Install upgraded packages
pip install -r requirements.txt

# Verify Django version (should show 4.2.x)
python -m django --version
```

## Step 4: Run Migrations

```bash
# Make migrations (if any changes needed)
python manage.py makemigrations

# Apply migrations
python manage.py migrate
```

## Step 5: Clear Browser Cache

**IMPORTANT:** Before testing, clear your browser cache:

### Chrome/Edge:
1. Press `Ctrl + Shift + Delete` (Windows) or `Cmd + Shift + Delete` (Mac)
2. Select "Cached images and files"
3. Click "Clear data"

### Firefox:
1. Press `Ctrl + Shift + Delete` (Windows) or `Cmd + Shift + Delete` (Mac)
2. Select "Cache"
3. Click "Clear Now"

**OR** Use Incognito/Private Mode: `Ctrl + Shift + N` (Chrome/Edge) or `Ctrl + Shift + P` (Firefox)

## Step 6: Start Development Server

```bash
python manage.py runserver
```

## Step 7: Test Each Page

### 1. Landing Page (http://127.0.0.1:8000/)
- [ ] Page loads correctly
- [ ] Navigation links are DARK and VISIBLE (not white)
- [ ] "Get Started" button is red and visible
- [ ] "View Stock Exchange" button has white border
- [ ] Quick Links section shows 4 links with DARK text on light background
- [ ] Resize browser window - page should adapt smoothly
- [ ] Test on mobile view (Ctrl+Shift+M in Chrome)

### 2. Registration Page (http://127.0.0.1:8000/register/)
- [ ] Page is visible (not blank)
- [ ] Logo shows at top
- [ ] Form has 4 fields: Username, Email, Password1, Password2
- [ ] Submit button is orange/red
- [ ] Try submitting empty form - RED error messages should appear
- [ ] Try password mismatch - error should show in RED
- [ ] Try registering successfully - should redirect to /home/1/

### 3. Stock Exchange (http://127.0.0.1:8000/stock/)
- [ ] Page loads and shows drink prices

### 4. Admin Panel (http://127.0.0.1:8000/vv21/admin/)
- [ ] Login page appears

## Common Issues and Solutions

### Issue: "No module named 'psycopg2'"
**Solution:**
```bash
pip install psycopg2-binary
```

### Issue: CSS not updating
**Solution:**
1. Hard refresh: `Ctrl + F5` (Windows) or `Cmd + Shift + R` (Mac)
2. Clear browser cache completely
3. Use Incognito/Private browsing mode

### Issue: "No module named 'cgi'"
**Solution:** This is fixed by upgrading to Django 4.2

### Issue: Migration errors
**Solution:**
```bash
python manage.py migrate --run-syncdb
```

## What Was Fixed

1. ✅ **Landing Page Responsive CSS**
   - Added complete responsive design for all screen sizes
   - Navigation adapts to mobile screens
   - Typography scales properly

2. ✅ **Navigation Link Colors**
   - Changed from white to dark color (#3d434f)
   - Now clearly visible

3. ✅ **Quick Links Colors**
   - Changed to dark text (#3d434f) on light background
   - All 4 links now visible

4. ✅ **Registration Page Visibility**
   - Removed `body { display: none; }` that was hiding page on desktop
   - Added desktop/tablet styles
   - Form now works on all screen sizes

5. ✅ **Error Message Visibility**
   - Removed `form p { display: none; }`
   - Error messages now show in red (#ff6b6b)
   - Validation errors clearly visible

6. ✅ **Django Upgraded**
   - Upgraded from 3.1.7 to 4.2.x (LTS)
   - Python 3.13 compatibility fixed
   - Added DEFAULT_AUTO_FIELD setting

## Testing Checklist Summary

```
Landing Page:
[ ] Navigation links visible and dark colored
[ ] Quick Links visible with dark text
[ ] Responsive on mobile

Registration Page:
[ ] Page visible on desktop
[ ] Form fields working
[ ] Error messages show in red
[ ] Can register successfully

All Pages:
[ ] No JavaScript errors in console (F12)
[ ] No CSS missing errors
```

## Need Help?

If you still see issues:
1. Make sure you cleared browser cache
2. Try Incognito/Private mode
3. Check browser console (F12) for errors
4. Restart the development server
