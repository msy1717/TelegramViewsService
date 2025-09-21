# 📖 Telegram Bot Commands Guide

## 👥 **For Regular Users**

### **Basic Commands**
| Command | Description |
|---------|-------------|
| `/start` | Welcome message and service overview |
| `/status` | Check all your orders, progress, and expiration dates |
| `/help` | Get help and available commands |

### **What Users Can Do**
✅ Track order progress and completion  
✅ Receive expiration notifications automatically  
✅ See detailed order information  
❌ Cannot create orders (admin-only)  

### **Example User Workflow**
```
User: /start
Bot: Shows welcome message and available services

User: /status  
Bot: Shows order progress: "Order ABC123 - Views: 150/500 completed, 25 days left"

Bot: (Automatic notification) "⚠️ Your order ABC123 expires tomorrow!"
```

---

## 🔧 **For Administrators**

### **Admin Panel Access**
| Command | Description |
|---------|-------------|
| `/admin` | Access the complete admin panel with all commands |

### **User Management**
| Command | Description | Example |
|---------|-------------|---------|
| `/add_admin <user_id>` | Add new administrator | `/add_admin 123456789` |
| `/remove_admin <user_id>` | Remove admin privileges | `/remove_admin 123456789` |
| `/user_stats <user_id>` | View user's order history and statistics | `/user_stats 123456789` |

### **Order Management**

#### **Create Orders (Admin Only)**
| Command | Description |
|---------|-------------|
| `/order` | Show order creation instructions |
| `/create_order <user_id> <service> <duration> <channel> <speed> [post_limit]` | Create new order for user |

**Service Types:**
- `view` - Post views (500 per post)
- `mute` - Channel muting (20 daily)
- `unmute` - Channel unmuting (30 daily) 
- `joining` - Channel joining (50 daily)
- `live_stream` - Live stream joining (30 per live)
- `poll_vote` - Poll voting (200 per poll)
- `reaction` - Post reactions (20 per post)

**Speed Modes:**
- `slow` - 50 actions per minute
- `medium` - 150 actions per minute
- `fast` - 300 actions per minute

**Examples:**
```bash
/create_order 123456789 view 30 https://t.me/channel_name medium 100
/create_order 987654321 joining 15 https://t.me/private_channel slow
```

#### **Order Monitoring**
| Command | Description | Example |
|---------|-------------|---------|
| `/list_orders` | View all orders in the system | `/list_orders` |
| `/order_details <order_id>` | Get detailed information about specific order | `/order_details ABC123` |
| `/update_order <order_id> <status>` | Change order status | `/update_order ABC123 paused` |
| `/delete_order <order_id>` | Permanently remove an order | `/delete_order ABC123` |

**Valid Order Statuses:** `active`, `paused`, `completed`, `cancelled`

### **Userbot Session Management**

#### **Adding Userbot Accounts**
| Step | Command | Description | Example |
|------|---------|-------------|---------|
| 1 | `/add_userbot <phone_number>` | Start adding new userbot | `/add_userbot +1234567890` |
| 2 | `/verify_userbot <phone> <code> [password]` | Complete verification | `/verify_userbot +1234567890 12345` |

**For 2FA Accounts:**
```bash
/verify_userbot +1234567890 12345 mypassword
```

#### **Managing Userbot Accounts**
| Command | Description | Example |
|---------|-------------|---------|
| `/list_userbots` | View all userbot accounts and their status | `/list_userbots` |
| `/check_userbots` | Check connection status of all accounts | `/check_userbots` |
| `/connect_userbots` | Reconnect all userbot accounts | `/connect_userbots` |
| `/remove_userbot <phone>` | Remove userbot account | `/remove_userbot +1234567890` |
| `/test_userbot <phone> <channel>` | Test if userbot can join channels | `/test_userbot +1234567890 https://t.me/test` |

### **System Operations**
| Command | Description |
|---------|-------------|
| `/process_orders` | Manually process pending orders |
| `/check_expiring` | Check for orders expiring tomorrow and send notifications |
| `/system_stats` | View complete system statistics |

---

## 🚀 **Complete Setup Workflow**

### **Step 1: Set Up Admin Access**
```bash
Admin: /add_admin 123456789
Bot: ✅ User 123456789 added as admin.
```

### **Step 2: Add Userbot Sessions**
```bash
# Start adding userbot
Admin: /add_userbot +1234567890
Bot: 📱 Adding userbot for +1234567890. Phone code will be sent to this number.
Bot: 📲 Phone code sent to +1234567890. Use: /verify_userbot +1234567890 <code>

# Complete verification
Admin: /verify_userbot +1234567890 12345
Bot: ✅ Userbot Added Successfully!
     📱 Phone: +1234567890
     👤 Name: John Doe
     🆔 ID: 987654321
```

### **Step 3: Create Orders for Users**
```bash
Admin: /create_order 111222333 view 30 https://t.me/target_channel medium 500
Bot: ✅ Order Created Successfully!
     🆔 Order ID: ABC12345
     👤 User ID: 111222333
     📋 Service: View
     ⏱️ Duration: 30 days

# User automatically receives notification:
# 🎉 New Order Placed for You!
# 🆔 Order ID: ABC12345
# 📋 Service: View
# ⏱️ Duration: 30 days
```

### **Step 4: Monitor and Manage**
```bash
# Check system status
Admin: /system_stats
Bot: 📊 System Statistics
     Orders: Total: 25, Active: 20
     Users: Total Users: 50
     Userbots: Total: 100, Connected: 95

# Process orders manually
Admin: /process_orders
Bot: ✅ Processed 15 orders successfully.

# Check expiring orders
Admin: /check_expiring
Bot: 📬 Sent 3 expiration notifications.
```

---

## ⚙️ **Service Packages & Limits**

| Service | Daily Limit | Unit | Description |
|---------|-------------|------|-------------|
| **Views** | Unlimited | 500 per post | Channel post viewing |
| **Mute** | 20 | Per day | Channel notification muting |
| **Unmute** | 30 | Per day | Channel notification unmuting |
| **Joining** | 50 | Per day | Channel/group joining |
| **Live Stream** | 30 | Per live | Live stream participation |
| **Poll Vote** | Unlimited | 200 per poll | Poll voting |
| **Reactions** | 20 | Per post | Post reactions |

## ⚡ **Speed Control**

| Speed Mode | Rate | Risk Level | Recommended Use |
|------------|------|------------|-----------------|
| **Slow** | 50/minute | Low | Safe for long-term accounts |
| **Medium** | 150/minute | Medium | Balanced performance |
| **Fast** | 300/minute | High | Quick results, higher ban risk |

---

## 🔒 **Security & Best Practices**

### **Admin Management**
- Keep admin list small and trusted
- Regularly review admin access with `/system_stats`
- Remove inactive admins with `/remove_admin`

### **Userbot Safety**
- Test new accounts with `/test_userbot` before scaling
- Monitor health with `/check_userbots` regularly
- Start with slow speed modes to avoid rate limits
- Add accounts gradually, not all at once

### **Order Management**
- Use appropriate speed modes based on account age
- Monitor order progress with `/list_orders`
- Set reasonable post limits to avoid suspicion
- Process orders during peak hours for better blending

### **System Maintenance**
- Run `/check_expiring` weekly to ensure notifications work
- Use `/system_stats` to monitor overall health
- Keep userbot sessions active with `/connect_userbots`

---

## 🚨 **Troubleshooting**

### **Common Issues**
| Problem | Solution | Command |
|---------|----------|---------|
| Userbot not connecting | Reconnect accounts | `/connect_userbots` |
| Order not processing | Manual processing | `/process_orders` |
| Missing notifications | Check expiring manually | `/check_expiring` |
| Account banned | Remove and replace | `/remove_userbot <phone>` |

### **Emergency Commands**
- **Stop all orders**: `/update_order <order_id> paused` for each active order
- **Check system health**: `/system_stats`
- **Reconnect everything**: `/connect_userbots`

---

## 📞 **Support**

For technical issues or questions:
1. Check this command guide first
2. Use `/system_stats` to diagnose issues
3. Contact the system administrator
4. Keep logs of error messages for troubleshooting
