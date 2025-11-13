// Hapus import yang bermasalah dan ganti dengan simulasi/mock di bawah
// import Layout from '@/components/ui/Layout';
// import { truncateString } from '@/lib/utils';
import React from 'react';

// --- SIMULASI IMPOR DAN ALIAS UNTUK MENGHINDARI RESOLUSI PATH ERROR ---

// SIMULASI: Layout Component
const Layout = ({ children }: { children: React.ReactNode }) => (
    <div className="min-h-screen bg-gray-50 lg:pl-64 p-8">
        <header className="mb-8 p-4 bg-white shadow rounded-xl">
            <h1 className="text-xl font-bold text-indigo-700">AMAK - Mock Layout (Dashboard)</h1>
        </header>
        {children}
    </div>
);

// SIMULASI: Utility Function (truncateString)
const truncateString = (str: string | null | undefined, maxLength: number = 20): string => {
    if (!str) return 'N/A';
    return str.length > maxLength ? str.substring(0, maxLength) + '...' : str;
};

// ----------------------------------------------------------------------

// --- MOCK RBAC & PRISMA SETUP ---
type Role = 'Admin' | 'PK';
const MOCK_USER_ROLE: Role = 'Admin'; // Ganti ke 'PK' untuk tes tampilan PK
const MOCK_CELL_GROUP_ID = 'group-1'; 
// ---------------------------------

// Asumsi Model Type
type DashboardStats = {
    totalMembers: number;
    totalGroups: number;
    myGroup: { name: string, activeMembers: number, latestAttendanceRate: number | null };
};

// Mock Data
const mockDashboardData: DashboardStats = {
    totalMembers: 125,
    totalGroups: 8,
    myGroup: {
        name: 'Komsel Pemuda A',
        activeMembers: 15,
        latestAttendanceRate: 85, // Persen
    },
};


// Simulasi Server Side Fetch Dashboard Data
async function fetchDashboardData() {
    // Di sini akan ada query ke Prisma untuk:
    // 1. Total Anggota (Person/CellGroupMember)
    // 2. Total Komsel (CellGroup)
    // 3. Data Komsel User (Jika PK)
    
    // Admin View: Tampilkan Total seluruhnya
    if (MOCK_USER_ROLE === 'Admin') {
        return {
            totalMembers: mockDashboardData.totalMembers,
            totalGroups: mockDashboardData.totalGroups,
            myGroup: null,
        };
    }
    
    // PK View: Tampilkan data Komselnya
    return {
        totalMembers: mockDashboardData.myGroup.activeMembers, // PK hanya lihat member di groupnya
        totalGroups: 1,
        myGroup: mockDashboardData.myGroup,
    };
}

const StatCard = ({ title, value, unit }: { title: string, value: string | number, unit: string }) => (
    <div className="bg-white p-6 rounded-xl shadow-lg border-l-4 border-indigo-500">
        <p className="text-sm font-medium text-gray-500">{title}</p>
        <div className="flex items-end justify-between mt-1">
            <p className="text-3xl font-bold text-gray-900">{value}</p>
            <span className="text-base font-semibold text-indigo-600">{unit}</span>
        </div>
    </div>
);

const TrendChartPlaceholder = () => (
    <div className="bg-white p-6 rounded-xl shadow-lg">
        <h2 className="text-xl font-semibold mb-4 text-gray-700">Tren Kehadiran (6 Bulan Terakhir)</h2>
        <div className="h-64 flex items-center justify-center bg-gray-100 rounded-lg border-2 border-dashed border-gray-300">
            <p className="text-gray-500 font-medium">Placeholder Grafik (Integrasi Chart.js/Recharts)</p>
        </div>
        <p className="mt-3 text-sm text-gray-500">Data ini menampilkan rata-rata persentase kehadiran Komsel Anda/Seluruh Komsel dari waktu ke waktu.</p>
    </div>
);


export default async function DashboardPage() {
    const data = await fetchDashboardData();
    const isAdmin = MOCK_USER_ROLE === 'Admin';
    
    return (
        <Layout>
            <div className="max-w-7xl mx-auto space-y-8">
                <h1 className="text-3xl font-bold text-gray-900">
                    Dashboard AMAK | Selamat Datang, {isAdmin ? 'Admin' : 'PK'}!
                </h1>
                
                {/* Ringkasan Statistik */}
                <div className="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-6">
                    <StatCard 
                        title={isAdmin ? 'Total Kelompok Sel' : 'Komsel Saya'} 
                        value={isAdmin ? data.totalGroups : truncateString(data.myGroup?.name, 15) || 'N/A'}
                        unit={isAdmin ? 'Komsel' : ''}
                    />
                    <StatCard 
                        title={isAdmin ? 'Total Anggota Terdaftar' : 'Anggota Aktif Saya'} 
                        value={data.totalMembers}
                        unit="Orang"
                    />
                    
                    {/* Data Spesifik PK/Admin */}
                    {data.myGroup && (
                        <StatCard 
                            title="Rata-rata Kehadiran Terakhir" 
                            value={data.myGroup.latestAttendanceRate || 0}
                            unit="%"
                        />
                    )}
                    
                    {isAdmin && (
                        <StatCard 
                            title="Pertemuan Minggu Ini" 
                            value={5}
                            unit="Kali"
                        />
                    )}
                </div>
                
                {/* Tren Kehadiran */}
                <TrendChartPlaceholder />
                
                {/* Aktivitas Terakhir (Placeholder) */}
                <div className="bg-white p-6 rounded-xl shadow-lg">
                    <h2 className="text-xl font-semibold mb-4 text-gray-700">Aktivitas & Notifikasi Terbaru</h2>
                    <ul className="space-y-3">
                        <li className="p-3 border rounded-lg bg-indigo-50 text-indigo-700">Absensi Komsel Pemuda A berhasil disimpan oleh PK Jane Smith.</li>
                        <li className="p-3 border rounded-lg bg-gray-50">Admin menambahkan Anggota baru: Yanto Widodo.</li>
                        <li className="p-3 border rounded-lg bg-gray-50">Komsel Dewasa B belum mengambil absensi selama 2 minggu.</li>
                    </ul>
                </div>

            </div>
        </Layout>
    );
}
