# viarthe-lab-3d
Site oficial da Viarthe Lab 3D

# Criar o projeto
npx create-next-app@latest viarthe-lab-3d --typescript --tailwind --eslint --app --use-npm

# Entrar na pasta
cd viarthe-lab-3d

# Instalar dependências principais
npm install \
@prisma/client \
prisma \
framer-motion \
gsap \
three \
@react-three/fiber \
@react-three/drei \
next-auth \
@auth/prisma-adapter \
react-hook-form \
@hookform/resolvers \
zod \
axios \
zustand \
lucide-react \
react-icons \
clsx \
tailwind-merge \
bcryptjs \
jsonwebtoken \
date-fns \
cloudinary \
sharp \
react-hot-toast \
sonner \
swiper \
embla-carousel-react \
@tanstack/react-query \
@tanstack/react-table \
recharts \
uploadthing \
@uploadthing/react \
@uploadthing/next \
stripe \
mercadopago \
nodemailer \
resend \
uuid

# Dependências de desenvolvimento
npm install -D \
@types/node \
@types/react \
@types/react-dom \
@types/three \
prettier \
prettier-plugin-tailwindcss \
eslint-config-prettier \
tsx

# Inicializar Prisma
npx prisma init

# Inicializar Git
git init
git add .
git commit -m "Projeto inicial"

# Rodar o projeto
npm run dev
