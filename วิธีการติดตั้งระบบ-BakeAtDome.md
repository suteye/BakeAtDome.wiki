## แบบ manual
  1. ทำการอัพเดทระบบด้วยคำสั่ง   `sudo yum update -y`
  1. ดาวน์โหลด git ด้วยคำสั่ง    `sudo yum install git -y`
  1. ดาวน์โหลด และ ติดตั้ง node.js ด้วยคำสั่ง                                                                                                            
     * `sudo yum install gcc-c++ make -y`    
     * `curl -sL https://rpm.nodesource.com/setup_16.x | sudo -E bash -`      
     * `sudo yum install nodejs -y`
  1. ทำการตั้งค่า mongoDB ด้วยคำสั่ง  
     * `touch mongodb-org-6.0.repo`    
     *  `echo "[mongodb-org-6.0]" >> mongodb-org-6.0.repo`                           
     *  `echo "name=MongoDB Repository" >> mongodb-org-6.0.repo`       
     *  `echo "baseurl=https://repo.mongodb.org/yum/amazon/2/mongodb-org/6.0/x86_64/" >> mongodb-org-6.0.repo`
     *  `echo "gpgcheck=1" >> mongodb-org-6.0.repo`
     *  `echo "enabled=1" >> mongodb-org-6.0.repo`
     *  `echo "gpgkey=https://www.mongodb.org/static/pgp/server-6.0.asc" >> mongodb-org-6.0.repo`
     *  `sudo mv mongodb-org-6.0.repo /etc/yum.repos.d/`

1. ดาวน์โหลด และ ติดตั้ง mongoDB ด้วยคำสั่ง `sudo yum install -y mongodb-org`
1. เปิดใข้งาน mongoDb ด้วยคำสั่ง `sudo systemctl start mongod`
1. ตรวจสอบว่า mongoDB ทำงานแล้ว `sudo systemctl status mongod`
1. ติดตั้ง pm2 ด้วยคำสั่ง `npm install -g pm2`
1. ติดตั้งระบบ Bake@Dome 
   * `git clone https://github.com/suteye/BakeAtDome.git.`
   * `cd frontend`
   * `npm install pm2 start 'npm start' -n 'frontend'`
   * `cd ..`
   * `cd backend`
   * `npm install pm2 start 'npm run server' -n 'backend'`
1. เข้าไปที่ browser และใส่ url ดังนี้ http://<Public IPv4 address your ec2 instances>:3000/

## แบบที่ใช้ shell script ร่วมกับ container
  *