pipeline {
    agent any

    environment {
        ANSIBLE_SERVER = "167.99.136.157"
        REMOTE_DIR     = "/root"
    }

    stages {

        stage("Copy files to Ansible server") {
            steps {
                echo "Copying Ansible files to control node"

                sshagent(['ansible-server-key']) {
                    sh """
                      scp -o StrictHostKeyChecking=no ansible/* \
                      root@${ANSIBLE_SERVER}:${REMOTE_DIR}
                    """
                }

                withCredentials([
                    sshUserPrivateKey(
                        credentialsId: 'ec2-server-key',
                        keyFileVariable: 'KEYFILE'
                    )
                ]) {
                    sshagent(['ansible-server-key']) {
                        sh """
                          scp -o StrictHostKeyChecking=no \$KEYFILE \
                          root@${ANSIBLE_SERVER}:${REMOTE_DIR}/ssh-key.pem

                          ssh root@${ANSIBLE_SERVER} \
                          'chmod 600 ${REMOTE_DIR}/ssh-key.pem'
                        """
                    }
                }
            }
        }

        stage("Execute Ansible Playbook") {
            steps {
                echo "Running Ansible playbook on control node"

                withCredentials([
                    sshUserPrivateKey(
                        credentialsId: 'ansible-server-key',
                        keyFileVariable: 'KEYFILE',
                        usernameVariable: 'USER'
                    )
                ]) {
                    sshCommand(
                        remote: [
                            name: 'ansible-server',
                            host: ANSIBLE_SERVER,
                            user: USER,
                            identityFile: KEYFILE,
                            allowAnyHosts: true
                        ],
                        command: '''
                          set -e
                          chmod +x prepare-ansible-server.sh
                          ./prepare-ansible-server.sh
                          ansible-playbook my-playbook.yaml
                        '''
                    )
                }
            }
        }
    }
}
