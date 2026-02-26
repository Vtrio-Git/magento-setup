pipeline {
    agent any
    
    options {
        buildDiscarder(logRotator(numToKeepStr: '15'))
        timestamps()
        ansiColor('xterm')
    }
    
    parameters {
        string(name: 'TARGET_HOST', defaultValue: '', description: 'Target server hostname or IP')
        string(name: 'SSH_USER', defaultValue: 'root', description: 'SSH username')
        password(name: 'SSH_PASSWORD', defaultValue: '', description: 'SSH password')
        password(name: 'SUDO_PASSWORD', defaultValue: '', description: 'Sudo password (for non-root)')
        string(name: 'domain_name', defaultValue: '', description: 'Domain name (e.g., example.com)')
        choice(name: 'php_version', choices: ['8.3', '8.4', '8.2', '8.1', '8.0'], description: 'PHP version')
        choice(name: 'os_version', choices: ['3.3.0', '3.0.0', '2.19.4'], description: 'OpenSearch version')
        string(name: 'magento_public_key', defaultValue: '', description: 'Magento Public Key')
        password(name: 'magento_private_key', defaultValue: '', description: 'Magento Private Key')
        choice(name: 'magento_version', choices: ['2.4.8', '2.4.7', '2.4.6', '2.4.5'], description: 'Magento version')
        choice(name: 'ANSIBLE_VERBOSITY', choices: ['0', '1', '2'], description: 'Verbosity (0=quiet)')
    }
    
    stages {
        stage('🔍 Validate') {
            steps {
                script {
                    echo "Validating configuration..."
                    
                    def required = [
                        'TARGET_HOST': params.TARGET_HOST,
                        'SSH_PASSWORD': params.SSH_PASSWORD,
                        'domain_name': params.domain_name,
                        'magento_public_key': params.magento_public_key,
                        'magento_private_key': params.magento_private_key
                    ]
                    
                    required.each { name, value ->
                        if (!value) error("❌ ${name} is required")
                    }
                    
                    if (params.SSH_USER != 'root' && !params.SUDO_PASSWORD) {
                        error("❌ SUDO_PASSWORD required for non-root user")
                    }
                }
            }
        }
        
        stage('🔐 Generate Credentials') {
            steps {
                script {
                    def domainPrefix = params.domain_name.tokenize('.')[0].take(8).toLowerCase()
                    def dbSuffix = generateRandomLetters(4)
                    
                    env.FINAL_DB_USER = "${domainPrefix}_${dbSuffix}"
                    env.FINAL_DB_NAME = "${domainPrefix}_${dbSuffix}"
                    env.FINAL_SFTP_USER = domainPrefix
                    env.FINAL_DB_PASSWORD = generatePassword(16)
                    env.FINAL_MYSQL_ROOT_PASSWORD = generatePassword(16)
                    env.FINAL_SFTP_PASSWORD = generatePassword(16)
                    env.FINAL_OPENSEARCH_PASSWORD = generateComplexPassword(16)
                    env.MAGENTO_BACKEND_PASSWORD = generatePassword(16)
                    
                    echo "✓ Generated: ${env.FINAL_DB_NAME} / ${env.FINAL_DB_USER} / ${env.FINAL_SFTP_USER}"
                }
            }
        }
        
        stage('📥 Checkout') {
            steps {
                script {
                    checkout scm
                }
            }
        }
        
        stage('🚀 Deploy') {
            steps {
                script {
                    echo "Deploying to ${params.TARGET_HOST}..."
                    
                    def verbosity = params.ANSIBLE_VERBOSITY.toInteger() > 0 ? '-' + 'v' * params.ANSIBLE_VERBOSITY.toInteger() : ''
                    def becomeFlags = params.SSH_USER != 'root' ? '--become --become-method=sudo' : ''
                    
                    writeFile file: 'inventory.ini', text: "[target]\n${params.TARGET_HOST} ansible_user=${params.SSH_USER}"
                    
                    def ansibleCmd = """#!/bin/sh
set -e

# Install sshpass (required for password-based SSH)
echo "Checking for sshpass..."
if ! command -v sshpass >/dev/null 2>&1; then
    echo "Installing sshpass..."
    if command -v apk >/dev/null 2>&1; then
        apk add --no-cache sshpass
    elif command -v apt-get >/dev/null 2>&1; then
        apt-get update && apt-get install -y sshpass
    elif command -v yum >/dev/null 2>&1; then
        yum install -y sshpass
    else
        echo "ERROR: Cannot install sshpass - no supported package manager found"
        exit 1
    fi
    echo "✓ sshpass installed successfully"
else
    echo "✓ sshpass already available"
fi

# Install Python password libraries
echo "Installing Python dependencies..."
pip3 install passlib bcrypt || pip install passlib bcrypt
echo "✓ Python dependencies installed"

export ANSIBLE_HOST_KEY_CHECKING=False
ansible-playbook autosetup.yml -i inventory.ini \\
    -e ansible_password='${params.SSH_PASSWORD}' \\
    -e ansible_become_password='${params.SUDO_PASSWORD}' \\
    -e domain_name='${params.domain_name}' \\
    -e db_user='${env.FINAL_DB_USER}' \\
    -e db_password='${env.FINAL_DB_PASSWORD}' \\
    -e db_name='${env.FINAL_DB_NAME}' \\
    -e sftp_user='${env.FINAL_SFTP_USER}' \\
    -e sftp_password='${env.FINAL_SFTP_PASSWORD}' \\
    -e mysql_root_password='${env.FINAL_MYSQL_ROOT_PASSWORD}' \\
    -e php_version='${params.php_version}' \\
    -e opensearch_admin_password='${env.FINAL_OPENSEARCH_PASSWORD}' \\
    -e os_version='${params.os_version}' \\
    -e magento_version='${params.magento_version}' \\
    -e magento_public_key='${params.magento_public_key}' \\
    -e magento_private_key='${params.magento_private_key}' \\
    -e magento_backend_password='${env.MAGENTO_BACKEND_PASSWORD}' \\
    ${becomeFlags} ${verbosity}
"""
                    
                    writeFile file: 'run_ansible.sh', text: ansibleCmd
                    
                    sh """
                        chmod +x run_ansible.sh
                        docker run --rm --entrypoint /bin/sh \\
                            -v \${WORKSPACE}:/ansible -w /ansible \\
                            ansible22:1.0 ./run_ansible.sh
                    """
                }
            }
        }
    }

    post {
        success {
            script {
                def magentoProps = [:]
                if (fileExists('magento_credentials.properties')) {
                    try { magentoProps = readProperties file: 'magento_credentials.properties' } 
                    catch (Exception e) { }
                }
                
                def websiteUrl = magentoProps.WEBSITE_URL ?: "https://${params.domain_name}"
                def adminUrl = magentoProps.ADMIN_URL ?: "https://${params.domain_name}/admin"
                def adminUser = magentoProps.ADMIN_USER ?: "admin"
                def adminPassword = magentoProps.ADMIN_PASSWORD ?: env.MAGENTO_BACKEND_PASSWORD
                
                def credentials = """
════════════════════════════════════════════════════════════════════════════════════════
         🎉 DEPLOYMENT SUCCESSFUL - ${params.domain_name}
════════════════════════════════════════════════════════════════════════════════════════

📊 SERVER
   Host: ${params.TARGET_HOST}
   Domain: ${params.domain_name}

🗄️ DATABASE
   Name: ${env.FINAL_DB_NAME}
   User: ${env.FINAL_DB_USER}
   Password: ${env.FINAL_DB_PASSWORD}
   Root Password: ${env.FINAL_MYSQL_ROOT_PASSWORD}

📁 SFTP
   User: ${env.FINAL_SFTP_USER}
   Password: ${env.FINAL_SFTP_PASSWORD}

🛒 MAGENTO
   URL: ${websiteUrl}
   Admin: ${adminUrl}
   User: ${adminUser}
   Password: ${adminPassword}

🔍 OPENSEARCH
   User: admin
   Password: ${env.FINAL_OPENSEARCH_PASSWORD}

════════════════════════════════════════════════════════════════════════════════════════
⚠️  Please securely retrieve and save the required credentials from the build output
════════════════════════════════════════════════════════════════════════════════════════
"""
                
                echo credentials
                writeFile file: 'CREDENTIALS.txt', text: credentials
                archiveArtifacts artifacts: 'CREDENTIALS.txt'
            }
        }
        
        failure {
            echo "❌ Deployment failed - check logs above"
        }
        
        always {
            cleanWs()
        }
    }
}

// Generate random lowercase letters
def generateRandomLetters(int length) {
    def letters = 'abcdefghijklmnopqrstuvwxyz'
    def random = new Random()
    def result = ''
    for (int i = 0; i < length; i++) {
        result += letters[random.nextInt(letters.length())]
    }
    return result
}

// Generate password with uppercase, lowercase, and digits
def generatePassword(int length) {
    if (length < 10) {
        length = 10
    }
    
    def uppercase = 'ABCDEFGHIJKLMNOPQRSTUVWXYZ'
    def lowercase = 'abcdefghijklmnopqrstuvwxyz'
    def digits = '0123456789'
    def allChars = uppercase + lowercase + digits
    def random = new Random()
    
    // Start with required character types
    def password = ''
    password += uppercase[random.nextInt(uppercase.length())]
    password += lowercase[random.nextInt(lowercase.length())]
    password += digits[random.nextInt(digits.length())]
    
    // Fill remaining characters
    for (int i = 3; i < length; i++) {
        password += allChars[random.nextInt(allChars.length())]
    }
    
    // Shuffle the password
    def charArray = password.toCharArray()
    for (int i = charArray.length - 1; i > 0; i--) {
        int j = random.nextInt(i + 1)
        def temp = charArray[i]
        charArray[i] = charArray[j]
        charArray[j] = temp
    }
    
    return new String(charArray)
}

// Generate complex password with special characters for OpenSearch
def generateComplexPassword(int length) {
    if (length < 8) {
        length = 8
    }
    
    def uppercase = 'ABCDEFGHIJKLMNOPQRSTUVWXYZ'
    def lowercase = 'abcdefghijklmnopqrstuvwxyz'
    def digits = '0123456789'
    def special = '@#%^&*-_=+'
    def allChars = uppercase + lowercase + digits + special
    def random = new Random()
    
    // Start with required character types
    def password = ''
    password += uppercase[random.nextInt(uppercase.length())]
    password += lowercase[random.nextInt(lowercase.length())]
    password += digits[random.nextInt(digits.length())]
    password += special[random.nextInt(special.length())]
    
    // Fill remaining characters
    for (int i = 4; i < length; i++) {
        password += allChars[random.nextInt(allChars.length())]
    }
    
    // Shuffle the password
    def charArray = password.toCharArray()
    for (int i = charArray.length - 1; i > 0; i--) {
        int j = random.nextInt(i + 1)
        def temp = charArray[i]
        charArray[i] = charArray[j]
        charArray[j] = temp
    }
    
    return new String(charArray)
}