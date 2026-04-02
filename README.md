const { 
    default: makeWASocket, 
    useMultiFileAuthState, 
    DisconnectReason 
} = require('@whiskeysockets/baileys');
const { Boom } = require('@hapi/boom');
const qrcode = require('qrcode-terminal');

async function konekteBot() {
    // Sove sesyon an nan folder "auth_info" pou ou pa bezwen scan chak fwa
    const { state, saveCreds } = await useMultiFileAuthState('auth_info');

    const sock = makeWASocket({
        auth: state,
        printQRInTerminal: true, // Sa ap afiche QR code la
        browser: ["BenLaden-MD", "MacOS", "3.0.0"]
    });

    // Koute lè koneksyon an chanje
    sock.ev.on('connection.update', (update) => {
        const { connection, lastDisconnect } = update;
        if (connection === 'close') {
            const shouldReconnect = (lastDisconnect.error instanceof Boom)?.output?.statusCode !== DisconnectReason.loggedOut;
            console.log('Koneksyon fèmen poutèt: ', lastDisconnect.error, ', ap rekoumanse: ', shouldReconnect);
            if (shouldReconnect) konekteBot();
        } else if (connection === 'open') {
            console.log('Bot la konekte ak siksè! ✅');
        }
    });

    // Sove kredansyèl yo lè yo chanje
    sock.ev.on('creds.update', saveCreds);

    // Koute mesaj ki antre yo
    sock.ev.on('messages.upsert', async m => {
        const msg = m.messages[0];
        if (!msg.message || msg.key.fromMe) return;

        const tent = msg.message.conversation || msg.message.extendedTextMessage?.text;
        const from = msg.key.remoteJid;

        // Repons senp pou tès
        if (tent === '!pwent') {
            await sock.sendMessage(from, { text: 'BenLaden-MD aktif! ⚡' });
        }
    });
}

konekteBot();
