'use client'; 
// Menghilangkan import yang bermasalah dan menggantinya dengan simulasi di bawah
// import Layout from '@/components/ui/Layout';
// import { saveAttendanceAction, fetchGroupMembersForAttendance } from './actions';
// import { ActionResponse } from '@/lib/utils';

import { useFormStatus } from 'react-dom';
import React, { useState, useTransition, useEffect } from 'react';

// --- SIMULASI IMPOR DAN ALIAS UNTUK MENGHINDARI RESOLUSI PATH ERROR ---

// SIMULASI: Layout Component
const Layout = ({ children }: { children: React.ReactNode }) => (
    <div className="min-h-screen bg-gray-50 lg:pl-64 p-8">
        <header className="mb-8 p-4 bg-white shadow rounded-lg">
            <h1 className="text-xl font-bold text-indigo-700">AMAK - Mock Layout</h1>
        </header>
        {children}
    </div>
);

// SIMULASI: Utility Functions
// Mock cn function (menggabungkan class names)
const cn = (...classes: string[]) => classes.join(' ');
type ActionResponse = { success?: string; error?: string };

// SIMULASI: Server Actions
const fetchGroupMembersForAttendance = async () => {
    const mockMembers: Member[] = [
        { id: 'm1', personId: 'p1', cellGroupId: 'g1', person: { fullName: 'Budi Santoso' } },
        { id: 'm2', personId: 'p2', cellGroupId: 'g1', person: { fullName: 'Citra Dewi' } },
        { id: 'm3', personId: 'p3', cellGroupId: 'g1', person: { fullName: 'Dino Mahesa' } },
    ];
    // Ganti 'Komsel Dewasa A (Mock)' dengan groupName yang sesuai jika menggunakan data nyata
    return { members: mockMembers, groupName: 'Komsel Dewasa A (Mock)', error: undefined };
};

const saveAttendanceAction = async (formData: FormData): Promise<ActionResponse> => {
    // Simulasi penyimpanan
    console.log("Simulasi data kehadiran yang diterima:", formData);
    return { success: 'Simulasi Absensi berhasil disimpan.' };
};
// -----------------------------------------------------------------------------


// --- MOCK RBAC SETUP ---
type Role = 'Admin' | 'PK';
const MOCK_USER_ROLE: Role = 'PK'; 
// -----------------------

// Asumsi Model Type
type Member = { id: string, personId: string, cellGroupId: string, person: { fullName: string } };

// Komponen Status Form
function SubmitButton() {
  const { pending } = useFormStatus();
  return (
    <button
      type="submit"
      disabled={pending}
      className="w-full sm:w-auto px-6 py-3 bg-indigo-600 text-white font-semibold rounded-lg shadow-md hover:bg-indigo-700 transition duration-150 disabled:bg-indigo-400"
    >
      {pending ? 'Menyimpan Absensi...' : 'Simpan Absensi'}
    </button>
  );
}

// Komponen Utama Absensi Cepat (Server Component)
export default async function AttendancePage() {
  // Hanya PK yang diizinkan
  if (MOCK_USER_ROLE !== 'PK') {
    return (
      <Layout>
        <div className="max-w-xl mx-auto p-8 bg-white rounded-xl shadow-lg mt-10 text-center">
          <h1 className="text-3xl font-bold text-red-600 mb-4">Akses Ditolak</h1>
          <p className="text-gray-600">Hanya Pemimpin Komsel (PK) yang dapat mengakses modul Absensi Cepat.</p>
        </div>
      </Layout>
    );
  }
  
  const { members, groupName, error } = await fetchGroupMembersForAttendance();
  
  if (error) {
    return (
      <Layout>
        <div className="max-w-xl mx-auto p-8 bg-red-100 border border-red-400 text-red-700 rounded-xl shadow-lg mt-10 text-center">
          <h1 className="text-xl font-bold mb-2">Error Mengambil Data</h1>
          <p>{error}</p>
        </div>
      </Layout>
    );
  }

  if (members.length === 0) {
    return (
      <Layout>
        <div className="max-w-xl mx-auto p-8 bg-yellow-100 border border-yellow-400 text-yellow-700 rounded-xl shadow-lg mt-10 text-center">
          <h1 className="text-xl font-bold mb-2">Tidak Ada Anggota Aktif</h1>
          <p>Kelompok Sel Anda ({groupName}) tidak memiliki anggota aktif untuk diabsen.</p>
        </div>
      </Layout>
    );
  }

  // Meneruskan simulasi Server Action ke Client Component
  return (
    <Layout>
      <AttendanceForm 
        members={members} 
        groupName={groupName} 
        action={saveAttendanceAction} // Menggunakan mock action
      />
    </Layout>
  );
}


// Client Component untuk Form Absensi
const AttendanceForm = ({ members, groupName, action }: { 
    members: Member[], 
    groupName: string, 
    action: (formData: FormData) => Promise<ActionResponse> 
}) => {
    const [isPending, startTransition] = useTransition();
    const [message, setMessage] = useState<ActionResponse>({});
    // Inisialisasi semua anggota sebagai 'present'
    const [attendanceState, setAttendanceState] = useState<{ [key: string]: 'present' | 'absent' }>(
      members.reduce((acc, member) => ({ ...acc, [member.personId]: 'present' }), {} as { [key: string]: 'present' | 'absent' })
    );

    useEffect(() => {
        if (message.success || message.error) {
            const timer = setTimeout(() => setMessage({}), 7000);
            return () => clearTimeout(timer);
        }
    }, [message]);

    const handleToggle = (personId: string) => {
        setAttendanceState(prev => ({
            ...prev,
            [personId]: prev[personId] === 'present' ? 'absent' : 'present'
        }));
    };

    const handleSubmit = (formData: FormData) => {
        setMessage({});
        // Tambahkan data kehadiran ke FormData
        Object.entries(attendanceState).forEach(([personId, status]) => {
            // Format: member-<personId> = present/absent
            formData.append(`member-${personId}`, status);
        });
        
        // Tambahkan ID Komsel (contoh mock)
        if (members.length > 0) {
            formData.append('cellGroupId', members[0].cellGroupId);
        }

        startTransition(async () => {
            const result = await action(formData);
            setMessage(result);
            if (result.success) {
                // Reset state to default 'present' after successful submission
                setAttendanceState(
                    members.reduce((acc, member) => ({ ...acc, [member.personId]: 'present' }), {})
                );
            }
        });
    };

    return (
        <div className="max-w-3xl mx-auto space-y-8">
            <h1 className="text-3xl font-bold text-gray-900">Absensi Cepat</h1>
            <p className="text-xl font-medium text-indigo-600">Kelompok Sel: {groupName}</p>
            
            <form action={handleSubmit} className="space-y-6 bg-white p-6 rounded-xl shadow-lg">
                <label htmlFor="attendanceDate" className="block text-sm font-medium text-gray-700">Tanggal Absensi</label>
                <input 
                    id="attendanceDate"
                    type="date" 
                    name="attendanceDate" 
                    required 
                    // Set default ke tanggal hari ini dalam format YYYY-MM-DD
                    defaultValue={new Date().toISOString().split('T')[0]} 
                    className="w-full p-3 border border-gray-300 rounded-lg focus:ring-indigo-500 focus:border-indigo-500"
                    disabled={isPending}
                />
                
                {message.success && (
                    <p className="p-3 bg-green-100 text-green-700 rounded-lg font-medium">{message.success}</p>
                )}
                {message.error && (
                    <p className="p-3 bg-red-100 text-red-700 rounded-lg font-medium">{message.error}</p>
                )}
                
                <h3 className="text-xl font-semibold pt-4 border-t text-gray-700">Daftar Anggota</h3>

                <div className="space-y-4">
                    {members.map((member) => (
                        <div 
                            key={member.personId} 
                            className="flex items-center justify-between p-3 border-b hover:bg-gray-50 transition-colors rounded-md"
                        >
                            <span className="text-lg font-medium text-gray-800">{member.person.fullName}</span>
                            <button
                                type="button"
                                onClick={() => handleToggle(member.personId)}
                                disabled={isPending}
                                className={cn(
                                    'px-4 py-2 text-sm font-bold rounded-full transition-colors w-24 text-center',
                                    attendanceState[member.personId] === 'present'
                                        ? 'bg-green-500 text-white hover:bg-green-600'
                                        : 'bg-red-200 text-red-700 hover:bg-red-300'
                                )}
                            >
                                {attendanceState[member.personId] === 'present' ? 'HADIR' : 'TIDAK'}
                            </button>
                        </div>
                    ))}
                </div>

                <div className="pt-4">
                    <SubmitButton />
                </div>
            </form>
        </div>
    );
};
